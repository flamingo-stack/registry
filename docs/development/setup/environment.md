> **Note:** The `registry` repository is a focused, declarative mirror of third-party container images (Flamingo's GHCR registry proxy), configured through `regsync-config.yaml` and synced by GitHub Actions. It does not ship a frontend `package.json` or backend `pom.xml`: there is no application server, build system, or runtime to install. Setting up a development environment here means setting up the tools to edit, validate, and test changes to that YAML configuration and its surrounding CI workflows.

# Development Environment Setup

## Overview

Unlike a typical application repository, `flamingo-stack/registry` holds configuration that drives an image-mirroring pipeline (`regsync`): it pulls allow-listed, version-pinned tags of third-party container images (Bitnami, cert-manager, NATS, and others) into `ghcr.io/flamingo-stack/*` so that other Flamingo/OpenFrame repositories can reference images through the organization's own registry namespace instead of pulling directly from upstream. Development here is almost entirely about editing `regsync-config.yaml` correctly and validating YAML/workflow changes before they run in CI.

```mermaid
flowchart LR
  dev[Developer Workstation] --> edit["Edit regsync-config.yaml"]
  edit --> ci["GitHub Actions Workflow"]
  ci --> regsync["regsync Sync Job"]
  regsync --> ghcr["ghcr.io/flamingo-stack/*"]
  ghcr --> consumers["Other Flamingo/OpenFrame Repos (Helm values, manifests)"]
```

Because this repository has no application dependency graph of its own (see the ecosystem summary below), there is no package manager, framework, or build tool to install — your setup work is almost entirely editor, YAML tooling, and GitHub CLI/Actions-related.

> The organization-wide code graph currently reports this repository with no published artifact and no recorded consumers, and coverage is **partial** — some repositories are not indexed, so this does not prove nothing depends on the images this repository mirrors. Treat `regsync-config.yaml` as a contract other teams may rely on even when the graph shows no visible consumer.

## Required Development Tools

| Tool | Purpose | Notes |
|---|---|---|
| Git | Clone and manage the repository | Required for any contribution workflow |
| GitHub CLI (`gh`) | Inspect workflow runs, open pull requests, view Actions logs | Recommended for working with `.github/workflows/*` without leaving the terminal |
| A YAML-aware editor or linter | Edit and validate `regsync-config.yaml` | See editor extensions below |
| `yamllint` or equivalent | Local YAML syntax validation before pushing | Catches indentation and structural errors before CI does |
| `actionlint` | Validate GitHub Actions workflow YAML | This repository's workflows are checked against `.github/actionlint.yaml` conventions used across Flamingo repositories |
| Docker (optional) | Inspect or test-pull mirrored images locally | Useful when verifying that a new `regsync-config.yaml` entry resolves to the expected tag |

Clone the repository with:

```bash
git clone https://github.com/flamingo-stack/registry.git
cd registry
```

> No `package.json`, `pom.xml`, CLI bootstrap files, shell setup scripts, or `docker-compose` files were found in this repository. There is no `npm install`, `mvn install`, or equivalent dependency-installation step to run. If your editor or linter needs a project-level config file, check the current contents of the repository root before assuming one exists.

## IDE Recommendations And Setup

Any editor with solid YAML support is sufficient. The two most common choices across Flamingo repositories:

### Visual Studio Code (Recommended)

VS Code is recommended because of its mature YAML and GitHub Actions tooling, and because its settings can be scoped per-repository via a workspace configuration.

1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. Open the cloned `registry` folder as the workspace root.
3. Install the extensions listed below.
4. Enable "format on save" for YAML files so indentation stays consistent with the rest of `regsync-config.yaml`.

### JetBrains IDEs (Alternative)

Any JetBrains IDE with the bundled YAML plugin (IntelliJ IDEA, WebStorm) works as well. Enable the "GitHub Actions" plugin if you plan to edit workflow files under `.github/workflows/`, so the IDE can surface schema errors inline.

## Editor Extensions/Plugins

| Extension | Editor | Why |
|---|---|---|
| YAML (Red Hat) | VS Code | Schema validation and auto-completion for `regsync-config.yaml` and workflow YAML |
| GitHub Actions | VS Code | Inline validation and IntelliSense for `.github/workflows/*.yml` |
| GitLens | VS Code | Blame/history view, useful when tracing why a `semverRange` or `allow` pattern was set a certain way |
| EditorConfig for VS Code | VS Code | Keeps indentation consistent if an `.editorconfig` is present |
| actionlint (via CLI, no dedicated extension required) | Any | Run from the terminal before pushing workflow changes |

> Avoid extensions that auto-reformat YAML aggressively (e.g., that collapse comments or reorder keys). `regsync-config.yaml` relies on `# ===` banner-style section comments and inline comments to document each image group; an aggressive formatter can strip these and break the review rules enforced on this file (see below).

## Environment Variables For Development

This repository does not define application environment variables (there is no backend `Config` class or frontend runtime-env module here). The environment variables that matter are the ones consumed by the sync workflow and by `regsync-config.yaml` itself at `envsubst` time:

| Variable | Used By | Purpose |
|---|---|---|
| `TARGET_REGISTRY` | `regsync-config.yaml` (every `target:` field) | Injected via `envsubst` at workflow runtime; every `target` field must read `${TARGET_REGISTRY}/<path>` rather than a hardcoded hostname such as `ghcr.io/flamingo-stack` |

When testing changes locally (for example, rendering `regsync-config.yaml` through `envsubst` to confirm the resulting targets look correct), export the variable the same way CI does:

```bash
export TARGET_REGISTRY="ghcr.io/flamingo-stack"
envsubst < regsync-config.yaml > /tmp/regsync-rendered.yaml
```

> Never hardcode a registry hostname directly into a `target:` field. The `TARGET_REGISTRY` indirection is what lets the same configuration file be pointed at a different registry without edits, and hardcoding it is treated as an error by this repository's active review rules (`REGISTRY-004-2`, `REGISTRY-003`).

No other secrets or credentials are read directly by `regsync-config.yaml`; registry authentication, if required for private source images, is handled by the surrounding GitHub Actions workflow rather than by variables you set on your own workstation. Refer to your environment configuration for any credentials a specific workflow run needs.

## Working With `regsync-config.yaml`

Since this file is the primary thing you will edit in a development environment here, keep the following conventions in mind — they are enforced by this repository's active review rules, not just stylistic preference:

- **Group entries under banner comments.** Every logical group of images must be preceded by a `# ===...===` section header with a category title, a short description, and an `# Includes:` line. Ungrouped entries are rejected.
- **Always declare a `semverRange` floor.** Every sync entry needs a lower-bound `semverRange` (for example `>=1.2.0`) under `tags` or each `tagSets` item, to avoid pulling the entire historical tag space. An `allow`-only pattern without a bound is only acceptable when the tag space is inherently small (e.g., a single pinned tag).
- **Keep `allow` patterns tight.** Tag patterns should match immutable, versioned tags (semver regexes, `v`-prefixed semver, `-alpine` suffixes, `-debian-N-rN` suffixes). `latest` is prohibited unless accompanied by an inline comment explaining the exception.
- **Alpine variants stay Alpine-only.** If an image is synced as its `-alpine` variant, the `allow` regex must end in `-alpine` and must not also match non-Alpine tags in the same block.
- **`target` mirrors `source`.** The target path must preserve the upstream org/image path exactly (e.g., `docker.io/bitnamilegacy/kafka` → `${TARGET_REGISTRY}/bitnamilegacy/kafka`), dropping only the `library/` prefix for Docker Hub official images. Remapping to a different path is only allowed for genuinely non-standard upstream namespaces, and must stay consistent across the whole group.
- **Bitnami images come from `bitnamilegacy`.** Use `docker.io/bitnamilegacy/<image>` as the source, never `docker.io/bitnami/<image>`.
- **Every entry uses `type: repository`.** Tag-level sync types bypass the `semverRange`/`allow` filtering this repository relies on and are not used.

A minimal mental model for a new entry:

```yaml
# ================================
# Category Name
# Short description of the group
# Includes: image-a, image-b
# ================================
- type: repository
  source: docker.io/bitnamilegacy/example-image
  target: ${TARGET_REGISTRY}/bitnamilegacy/example-image
  tags:
    allow:
      - '^[0-9]+\.[0-9]+\.[0-9]+$'
    semverRange: '>=1.0.0'
```

## GitHub Actions Workflows

Changes to `.github/workflows/*.yml` in this repository are subject to organization-wide conventions shared across Flamingo repositories:

- Workflow files generated and synced from the Flamingo hub (for example `.github/workflows/flamingo-code-review.yml` and `.github/workflows/code-documentation.yml`, plus `.github/actionlint.yaml`) must never be hand-edited locally — they are kept byte-identical across repositories and overwritten on the next hub sync. If one of those needs to change, the change belongs in the hub template.
- Any script a workflow fetches from the Flamingo hub at CI runtime must go through the shared `download_and_verify` function after `load_script_manifest`, checked against the hub's manifest SHA-256 — never pinned as a hash constant in the workflow YAML itself.

When developing locally, you will mostly be reading these workflows to understand how `TARGET_REGISTRY` is injected and how the sync job runs, rather than modifying the generated files directly.

## Validating Changes Before Pushing

A practical local loop, given the lack of a build system in this repository:

1. Edit `regsync-config.yaml`.
2. Run a YAML linter (`yamllint regsync-config.yaml`) to catch indentation/structural issues.
3. If you have `gh` installed, use it to inspect the most recent workflow run for the sync job and confirm expectations (`gh run list`, `gh run view`).
4. If you changed anything under `.github/workflows/`, run `actionlint` against the changed file(s) before opening a pull request.
5. Open a pull request against `flamingo-stack/registry`; this project does not use GitHub Issues or Discussions for tracking — discuss significant changes in the OpenMSP Slack community first if they affect other teams' image pulls.

For general onboarding steps before reaching this point, see the prerequisites and quick-start guidance, and for the broader development workflow once your tools are in place, see the local development guide.
