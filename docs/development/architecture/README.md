## Architecture Overview

> Registry is the `flamingo-stack/registry` repository. It is the OpenFrame platform's third-party image mirroring and release-registry layer: a `regsync-config.yaml`-driven configuration that pulls approved upstream container images into `ghcr.io/flamingo-stack/registry`, from which every other OpenFrame component (the OSS library, the SaaS Helm manifests, the CLI) pulls its container images rather than reaching out to Docker Hub, Quay, or other public registries directly.

The repository graph (`get_repo_ecosystem`) currently has partial coverage for this repository: it reports no upstream dependencies and no downstream consumers indexed, and explicitly warns that an empty consumer list is **not** proof that nothing depends on it — one neighboring repository is not indexed. Organization code rules, however, confirm the functional role described above: the Helm manifests repository enforces that every third-party image in `manifests/**/*.yaml` must be pulled through `ghcr.io/flamingo-stack/registry` rather than directly from upstream (rules `OPENFRAM-005-8` and `OPENFRAM-008-11`), which makes this repository the pull-through mirror those manifests depend on operationally, even though that relationship is not yet captured as a graph edge.

## High-Level Architecture

```mermaid
flowchart LR
    subgraph upstream [Upstream Public Registries]
        dockerhub[Docker Hub]
        quay[Quay.io]
        bitnami["docker.io/bitnamilegacy"]
    end

    subgraph registry_repo [registry Repository]
        config["regsync-config.yaml"]
        workflow["Sync Workflow (envsubst + regsync)"]
    end

    subgraph target [Target Registry]
        ghcr["ghcr.io/flamingo-stack/registry"]
    end

    subgraph consumers [Consuming Repositories]
        manifests["Helm Manifests (manifests/tenant, manifests/apps)"]
        cli["OpenFrame CLI (cluster providers, prerequisites)"]
        saas["openframe-saas sub-charts"]
    end

    dockerhub --> workflow
    quay --> workflow
    bitnami --> workflow
    config --> workflow
    workflow --> ghcr
    ghcr --> manifests
    ghcr --> saas
    ghcr --> cli
```

> The sync workflow is driven entirely by declarative configuration in `regsync-config.yaml`: there is no application code, service, or API surface in this repository. Its "architecture" is a configuration-as-pipeline pattern rather than a runtime service topology.

## Core Components

| Component | Responsibility | Where It Lives |
|---|---|---|
| `regsync-config.yaml` | Declares every sync entry: source image, target path, tag-matching rules (`allow` regex), and version floor (`semverRange`) | Repository root |
| Section header banners | Group related sync entries (e.g. databases, message brokers, cert-manager images) under a `# ===...===` banner with a description and an `# Includes:` list | Within `regsync-config.yaml` |
| `type: repository` sync entries | Each entry syncs an entire repository of tags (filtered by `allow`/`semverRange`), never a single tag, so new releases are picked up automatically within the declared bounds | Within `regsync-config.yaml` |
| `${TARGET_REGISTRY}` variable | Injected at runtime via `envsubst` in the sync workflow so the target hostname is never hardcoded | Referenced in every `target` field |
| Target registry (`ghcr.io/flamingo-stack/registry`) | The pull-through mirror that downstream repositories (Helm manifests, CLI, SaaS charts) reference as their single source of container images | External to this repo, produced by the sync |

## Data Flow

The data flow is a one-directional, scheduled mirroring pipeline: configuration declares what to sync, a workflow executes `regsync` against that configuration, and the result is a set of images available under the org's GHCR namespace for every consumer to pull.

```mermaid
sequenceDiagram
    participant Dev as Maintainer
    participant Config as "regsync-config.yaml"
    participant Workflow as Sync Workflow
    participant Upstream as "Upstream Registry (Docker Hub, Quay)"
    participant GHCR as "ghcr.io/flamingo-stack/registry"
    participant Manifests as "Helm Manifests Repo"

    Dev->>Config: Add or update a sync entry, with semverRange and allow pattern
    Workflow->>Config: Read sync entries at scheduled run
    Workflow->>Workflow: envsubst resolves TARGET_REGISTRY
    Workflow->>Upstream: Query available tags for each repository entry
    Upstream-->>Workflow: Tag list
    Workflow->>Workflow: Filter tags by allow regex and semverRange floor
    Workflow->>GHCR: Push matching image tags to the mirrored path
    Manifests->>GHCR: Pull image at deploy time, repository plus tag stamped by CI
    GHCR-->>Manifests: Image layers
```

Key points in this flow, enforced by the active code rules on `regsync-config.yaml`:

- **Every sync entry is a `repository` sync, not a tag sync** (`REGISTRY-005`), so the workflow re-evaluates the upstream tag list on each run rather than freezing a single pinned tag.
- **Every entry must declare a `semverRange` floor** (`REGISTRY-001`, `REGISTRY-001-2`) so the sync cannot silently pull the entire historical tag range of an upstream repository, which would waste bandwidth and could reintroduce end-of-life images.
- **`allow` tag patterns are restricted to immutable, versioned tags** (`REGISTRY-002-2`): semver regexes, `v`-prefixed semver, `-alpine` suffixes, or `-debian-N-rN` suffixes. `latest` is disallowed unless explicitly justified with an inline comment.
- **Alpine-variant blocks only allow `-alpine` tags** (`REGISTRY-002`), kept separate from non-Alpine blocks for the same image so a consumer selecting the small-footprint variant cannot accidentally receive the full image.
- **The `target` path mirrors the `source` path** under `${TARGET_REGISTRY}` (`REGISTRY-003`, `REGISTRY-005-2`): a vendor-namespaced image such as `docker.io/bitnamilegacy/kafka` keeps its namespace in the target (`${TARGET_REGISTRY}/bitnamilegacy/kafka`), while a Docker Hub library image (`docker.io/library/postgres`) drops the `library/` prefix at the target.
- **`target` always begins with the `${TARGET_REGISTRY}` variable** (`REGISTRY-004-2`), never a hardcoded hostname, because the actual registry hostname is substituted by the workflow via `envsubst` at run time, preserving portability across environments.
- **Bitnami images are sourced from `docker.io/bitnamilegacy/`**, not the deprecated `docker.io/bitnami/` namespace (`REGISTRY-010`), reflecting an upstream namespace migration this repository has already adopted.

## Key Design Decisions

### Declarative, Single-File Configuration

All sync behavior is expressed in one file, `regsync-config.yaml`. There is no custom sync service code in this repository: the workflow is a thin wrapper that resolves environment variables (`envsubst`) and hands the resulting configuration to the `regsync` tool. This keeps the entire mirroring policy auditable in a single diff and lets code review enforce structural rules (grouping, tag bounds, path fidelity) directly on the YAML.

### Mandatory Version Floors Over Unbounded Mirrors

Rather than mirroring "every tag of every image," each entry must declare a `semverRange` lower bound (`REGISTRY-001`, `REGISTRY-001-2`). This is a deliberate tradeoff: it costs more upfront configuration per image but prevents the mirror from silently growing to include obsolete, insecure, or end-of-life versions, and keeps sync bandwidth and storage proportional to what the platform actually consumes.

### Namespace- and Path-Preserving Mirroring

The target path is required to mirror the source path structure (`REGISTRY-003`, `REGISTRY-005-2`), with narrow, explicit exceptions (dropping `library/` for Docker Hub official images, or remapping only when the upstream registry itself uses a non-standard namespace, such as `quay.io/jetstack/cert-manager-*` becoming `${TARGET_REGISTRY}/cert-manager/cert-manager-*`). This keeps the mapping from upstream image to mirrored image predictable for anyone reading the Helm manifests that consume it, without needing to cross-reference a separate rename table.

### Environment-Injected Target Registry

The target registry hostname is never hardcoded in `regsync-config.yaml`; every `target` field begins with the `${TARGET_REGISTRY}` placeholder (`REGISTRY-004-2`), resolved by `envsubst` when the sync workflow runs. This decouples the configuration from any single registry hostname and is what allows the same configuration file to describe the mapping regardless of which concrete registry endpoint is active for a given run.

### Pull-Through Mirror as the Only Sanctioned Image Source

Downstream, the Helm manifests repository's active rules (`OPENFRAM-005-8`, `OPENFRAM-008-11`) require that all third-party container images referenced in `manifests/tenant/values.yaml` and `manifests/apps/values.yaml` be pulled from `ghcr.io/flamingo-stack/registry`, not directly from Docker Hub, Quay, or other upstream sources. That makes this repository's sync output the single sanctioned entry point for third-party images across the OpenFrame platform's deployments, centralizing both availability (an upstream outage or rate limit does not block a deploy) and provenance (every image in production has passed through one declared, reviewed configuration).

### Grouped, Self-Documenting Configuration

Sync entries are required to sit under named `# ===...===` banner comments with a category title, a one-line description, and an `# Includes:` list (`REGISTRY-003-2`, `REGISTRY-004`). This is a documentation-as-code choice: instead of a separate catalog of mirrored images, the configuration file itself stays human-readable and groups related entries (for example, a database group or a cert-manager group) so a reviewer can see at a glance why a given image is being mirrored.

## Related Development Docs

For environment setup and local development workflows that apply across OpenFrame repositories, see the shared development guide (`../README.md`), the environment setup reference (`../setup/environment.md`) and local development instructions (`../setup/local-development.md`). Security practices are covered in `../security/README.md`, testing conventions in `../testing/README.md`, and contribution guidelines in `../contributing/guidelines.md`. For a broader introduction to the OpenFrame platform this registry mirror supports, see `../../getting-started/introduction.md`, `../../getting-started/prerequisites.md`, `../../getting-started/quick-start.md`, and `../../getting-started/first-steps.md`.
