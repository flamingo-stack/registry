## Security

> This document describes the security practices enforced in **flamingo-stack/registry** and, where this repository operates as part of the broader Flamingo / OpenFrame ecosystem, the shared patterns a contributor must follow. Repository ecosystem lookups show no fresh graph of upstream dependencies or downstream consumers for this repository (coverage: `partial`), so avoid assuming integrations beyond what is documented here or in [`../architecture/README.md`](../architecture/README.md).

### What This Repository Is

Registry is the Flamingo Stack component responsible for mirroring and governing third-party container images into `ghcr.io/flamingo-stack/registry`, and for the GitHub Actions automation (`review`, `mine`, `sweep`-style jobs) that powers the organization's automated code review against the Flamingo hub. Its primary security-relevant surfaces are:

- `regsync-config.yaml` — declares which upstream images are synchronized into the org's GHCR mirror.
- `.github/workflows/*.yml` — CI workflows that fetch review/report scripts from the Flamingo hub, check out pull request content, and talk to `HUB_BASE_URL`.

Because this repository is infrastructure/CI-facing rather than an application with its own user-facing authentication surface, the sections below cover both the general patterns expected across Flamingo/OpenFrame repositories and the concrete controls enforced here.

---

### Authentication and Authorization Patterns

This repository itself does not define application-level login flows, but it participates in the wider OpenFrame security model and enforces its own CI-level identity/authorization gates.

**CI job authorization gating**

Every workflow job triggered by `pull_request` events must gate execution with an `if:` condition that checks, together:

1. The PR is not a draft (`pull_request.draft == false`)
2. The actor is not a bot (`pull_request.user.type != 'Bot'`)
3. The PR originates from the same repository, not a fork (`pull_request.head.repo.full_name == github.repository`)

All three conditions must be present at once — omitting any one of them lets a draft PR, a bot, or a forked PR trigger credentialed or expensive jobs. This is enforced on `.github/workflows/*.yml` in this repository.

**Credential scoping on checkout**

Any `actions/checkout` step inside a job that processes untrusted PR content (review, mine, sweep-style jobs) must set:

```yaml
- uses: actions/checkout@v4
  with:
    persist-credentials: false
```

This prevents a job handling potentially untrusted code from retaining a push-capable credential in its workspace for the rest of the job's lifetime. This is a hard requirement, not a suggestion, for every checkout step in a job that touches PR-sourced content.

**Application-level authentication (platform context)**

Elsewhere in the Flamingo/OpenFrame platform, authentication and authorization are centralized in a dedicated `SecurityConfig` per service (for example, the authorization service's Spring Security configuration). The pattern there is explicit:

> Custom `AuthenticationProvider` implementations must **not** be registered as Spring `@Bean`s. Doing so makes Spring Boot treat the custom provider as the *only* provider in the global `AuthenticationManager`, silently bypassing the `DaoAuthenticationProvider` wired to `UserDetailsService` and breaking all password logins. Custom providers are constructed inline inside the `SecurityFilterChain` bean and wired directly through the DSL (e.g. `tokenEndpoint(...).authenticationProvider(...)`).

If you work across repositories that define Spring Security configuration, replicate this inline-wiring pattern rather than registering providers as beans.

Tenant isolation at the data-access layer is enforced by a marker-interface convention: every persisted document that carries per-tenant data implements a `TenantScoped` marker interface, which is the mechanism a tenant-aware data template uses to enforce isolation checks at the repository layer. A document with a `tenantId` field that does not implement this marker silently bypasses tenant isolation — treat this as a hard requirement when touching persistence code in services that follow this convention.

---

### Data Encryption and Secure Storage

This repository does not define application data stores, but the controls below are the baseline expected anywhere data is persisted or transmitted across the organization's repositories, and they apply directly to this repository's own CI secrets handling:

- **Secrets never committed to source.** Credentials, tokens, and API keys must never appear as literal values in YAML, source, or configuration files. Where a GitOps-style configuration needs a secret, it is referenced as an environment-variable placeholder (for example `$DOGFOOD_TESTING_AND_QA_ENROLL_SECRET`), never as a literal.
- **Workloads run hardened and non-root.** Kubernetes manifests across the organization enforce a locked-down `securityContext` and `podSecurityContext`: `runAsNonRoot: true`, explicit non-zero `runAsUser`/`runAsGroup`, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `privileged: false`, `readOnlyRootFilesystem: true`, and `seccompProfile.type: RuntimeDefault`. A workload manifest missing any of these fields is treated as a security defect.
- **Images are mirrored through a controlled registry.** Third-party container images are not pulled directly from public registries (Docker Hub, quay.io, gcr.io) into deployments; they are synchronized through this repository's `regsync-config.yaml` into `ghcr.io/flamingo-stack/registry`, which other manifests then reference. This gives the organization a single, auditable point of control over what third-party binaries actually run in production.
- **API keys are never persisted in plaintext configuration.** In repositories that manage LLM/API credentials (such as the documentation pipeline's own CLI configuration), key fields are marked runtime-only, fetched from the system keyring at runtime, and explicitly excluded from any serialized `to_dict()`/config-file output. Treat this as the template for any new secret field in a configuration object: never serialize it, always exclude it with a visible comment marking it runtime-only.

> **Note:** This repository has no `package.json` or `pom.xml` recorded in the indexed material, and the ecosystem graph lists no published artifact, upstream dependency, or downstream consumer for it. Do not assume it exposes a database, object storage, or an application-level encryption layer — its security surface is CI automation and image-registry governance.

---

### Input Validation and Sanitization

Even in infrastructure-focused repositories like this one, external input arrives primarily through two channels: pull request content processed by CI, and environment variables consumed by workflow scripts. Both are untrusted by default.

**Validate before use in workflows**

Any workflow step that depends on an externally-supplied value (an environment variable such as `HUB_BASE_URL`, a PR title, a label) must validate that value before it is used in a shell command or an HTTP call. The pattern enforced in this repository's workflows is:

1. Validate the value is non-empty, failing loudly (`exit 1` with a descriptive `::error::` annotation) if it is not.
2. Normalize the value (for example stripping a trailing slash: `HUB_BASE_URL=${HUB_BASE_URL%/}`) and write the normalized form back to `$GITHUB_ENV` so every subsequent step sees the same clean value.

This validation-and-normalization step must be the *first* run step in any workflow that talks to the Flamingo hub, before any `curl` call is made — an empty or malformed origin must never silently produce a broken or double-slashed API path.

**Treat downloaded scripts as untrusted until verified**

Workflows in this repository fetch helper and report scripts from the Flamingo hub's `/api/ci/scripts` endpoint (its deprecated alias is `/api/doc-orchestrator/scripts`). These scripts are never executed on trust:

- They are downloaded only through the shared `download_and_verify` function, after `load_script_manifest` has loaded the hub's `manifest.json`.
- The expected SHA-256 digest comes from that manifest, served by the same deployment that serves the script bytes.
- `download_and_verify` refuses a script the manifest does not list, refuses a manifest entry that is not a 64-character hex SHA-256 digest, and exits with a `❌ HASH MISMATCH` message when the local `shasum -a 256` of the download differs from the manifest's digest.
- A `.sh` script is marked executable only **after** verification succeeds, never before.
- Hand-written variants of `download_and_verify` are not accepted — the function is checked byte-for-byte against the organization's single source implementation.

Explicitly forbidden regardless of context: `curl | bash` patterns, executing or sourcing a fetched script before verification, and fetching a script by any path other than `download_and_verify`. An optional script (one the job can run without) may be skipped with a warning if the manifest does not list it, but it must never be downloaded without a manifest entry to verify it against. Pinning script hashes directly in workflow YAML (`HASH_*` env vars) is retired — a pull-request run takes the workflow file from the PR head while scripts come from the deployed hub, so a hash pinned in YAML belongs to a different ref and will fail its own PR.

**Why this matters here specifically:** because `review`, `mine`, and similar jobs execute against pull request content from potentially external contributors, every input — the PR metadata used in `if:` gates, the hub URL used in `curl` calls, and the scripts fetched from the hub — is a point where unvalidated or unverified input becomes code execution or credential exposure. Treat any new workflow step that consumes PR-derived or environment-derived data with the same scrutiny.

---

### Common Security Vulnerabilities and Mitigations

| Vulnerability Class | How It Surfaces Here | Mitigation Enforced |
|---|---|---|
| Credential exfiltration via malicious PR | A fork PR triggers a job that still holds a push credential | `persist-credentials: false` on every checkout step in PR-processing jobs |
| Privilege escalation via bot/fork/draft PRs | An automated or unauthorized actor triggers a credentialed job | Combined `draft == false` + `user.type != 'Bot'` + same-repo `if:` gate on every `pull_request`-triggered job |
| Supply-chain tampering of CI scripts | A fetched helper/report script is altered in transit or at the source | Mandatory `download_and_verify` against the hub's `manifest.json` SHA-256, refusing unlisted or malformed digests |
| Script execution before verification | A script runs before its hash is checked | Scripts are made executable, and only executed, strictly after verification succeeds |
| Unbounded or stale image pulls | A `regsync-config.yaml` entry has no lower version bound | Every sync entry must declare a `semverRange` floor; Alpine-variant entries restrict `allow` patterns to the `-alpine` suffix; `latest` tags are prohibited without an explicit, commented justification |
| Unauthorized or unmirrored image sources | A manifest pulls an image directly from Docker Hub/quay.io/gcr.io | Third-party images are synced through `ghcr.io/flamingo-stack/registry`, the single controlled mirror |
| Privileged container escape | A workload runs as root or with excess Linux capabilities | `runAsNonRoot: true`, `capabilities.drop: [ALL]`, `privileged: false`, `readOnlyRootFilesystem: true`, `seccompProfile.type: RuntimeDefault` enforced across Kubernetes manifests |
| Broken tenant isolation | A document stores a `tenantId` but is not recognized by the isolation layer | Every tenant-scoped MongoDB document implements the `TenantScoped` marker interface so the tenant-aware data template enforces isolation |
| Authentication bypass via misconfigured Spring Security | A custom `AuthenticationProvider` registered as a bean replaces the default provider chain | Custom providers are wired inline inside the `SecurityFilterChain` DSL, never registered as a `@Bean` |
| Silent failure on malformed hub configuration | An empty or trailing-slash `HUB_BASE_URL` produces broken API calls with no clear error | Mandatory first-step validation that fails loudly (`exit 1`, `::error::`) and normalizes the value into `$GITHUB_ENV` |

---

### Security Testing and Code Review Guidelines

All code in this repository is subject to the organization's automated review, which enforces the active rule catalog shown above as `error` or `warn` severity findings. Before opening a pull request that touches `.github/workflows/*.yml` or `regsync-config.yaml`, check the current active rules with the hub's code-rules tool scoped to the files you are changing — rule sets evolve, and a rule can be added or tightened between reviews.

Practical guidelines when working in this repository:

- **Treat every workflow change as security-sensitive.** Any edit to a `.github/workflows/*.yml` file is implicitly a change to the repository's trust boundary: verify checkout steps still set `persist-credentials: false`, the `if:` gate is still complete, and any new hub call still validates `HUB_BASE_URL` first and downloads scripts only through `download_and_verify`.
- **Never hand-roll a verification routine.** If a new script needs to be fetched from the hub, call the existing `download_and_verify` function rather than writing a new curl-and-shasum sequence — hand-written variants are checked byte-for-byte against the canonical implementation and will be flagged.
- **Keep `regsync-config.yaml` changes auditable.** New image sync entries need a `semverRange` floor, a `type: repository` declaration, a `target` path that mirrors the source path under `${TARGET_REGISTRY}` (dropping `library/` only for Docker Hub official images), and placement under a named, bannered category comment block. Bitnami images are sourced from `docker.io/bitnamilegacy/`, not `docker.io/bitnami/`.
- **Pull requests to `config.js` or `.github/workflows/ci.yml` are validated in CI** with `renovate-config-validator --strict`, using dummy values injected for required secrets (such as `READ_REGISTRY_PAT`, `SAAS_TENANT_READ_CONTEXT`) so the validator can run without real credentials.
- **Cross-repository changes:** if your change affects a shared pattern (Spring Security configuration, tenant-scoped documents, Kubernetes `securityContext` blocks), look up how the pattern is implemented elsewhere in the organization before diverging from it — these are enforced conventions, not local style choices.

For the general contribution workflow (branching, PR process, local checks before pushing), see [`../contributing/guidelines.md`](../contributing/guidelines.md). For how to run and structure tests locally, see [`../testing/README.md`](../testing/README.md).

---

### Environment Variables and Secrets Management

**Never commit secrets.** No credential, API key, token, or password may appear as a literal value in a tracked file in this repository. Wherever a workflow or configuration needs a secret, it must be referenced as an environment variable or a placeholder resolved at runtime — for example `$DOGFOOD_TESTING_AND_QA_ENROLL_SECRET`-style references in GitOps YAML, or GitHub Actions `secrets.*` context values injected into `env:` blocks.

**Key environment variables used by this repository's automation:**

| Variable | Purpose | Handling Requirement |
|---|---|---|
| `HUB_BASE_URL` | Base URL of the Flamingo hub that serves CI scripts and the script manifest | Must be validated non-empty and normalized (trailing slash stripped) as the first run step in any workflow that calls the hub |
| `TARGET_REGISTRY` | Destination registry namespace for mirrored images | Injected at runtime via `envsubst`; every `target:` field in `regsync-config.yaml` must reference it as `${TARGET_REGISTRY}/...`, never a hardcoded hostname |
| `REGSYNC_VERSION` | Pinned version of the `regsync` binary installed in CI | Declared in a step-level `env:` block as `REGSYNC_VERSION: vX.Y.Z`; hardcoding the version in a curl URL or using `latest` is not permitted |
| `READ_REGISTRY_PAT` / `SAAS_TENANT_READ_CONTEXT` | Required inputs validated by `renovate-config-validator --strict` against `config.js` | CI injects dummy values for validation; real values are only ever supplied as GitHub Actions secrets, never committed |

**General rules for any new secret or credential value:**

1. Reference it through an environment variable or GitHub Actions secret — never as a literal in YAML, source, or a config file checked into the repository.
2. If it needs to be validated before use (for example a URL that must be well-formed, or a value that must not be empty), validate it in a dedicated, early step that fails loudly rather than allowing a later step to fail obscurely.
3. If it is a long-lived API key used by a config object, exclude it explicitly from any serialization method and document the exclusion with a comment marking the field as runtime-only, following the pattern used for LLM API keys stored in the system keyring.
4. Envsubst-based substitution of secrets or registry targets must write to a separate, clearly-named temporary file (e.g. `regsync-config-tmp.yaml`) rather than mutating the source file in place, keeping the substituted artifact visibly ephemeral.

For how to configure your local environment and `.env` files before running anything in this repository, see [`../setup/environment.md`](../setup/environment.md) and [`../setup/local-development.md`](../setup/local-development.md). For the broader onboarding path, see [`../../getting-started/introduction.md`](../../getting-started/introduction.md) and [`../../getting-started/prerequisites.md`](../../getting-started/prerequisites.md).

---

### Summary

```mermaid
flowchart TD
    PR[Pull Request] --> Gate{Draft, Bot, or Fork?}
    Gate -- Yes --> Blocked[Job Does Not Run]
    Gate -- No --> Checkout[Checkout with persist-credentials: false]
    Checkout --> Validate[Validate and Normalize HUB_BASE_URL]
    Validate --> Fetch[Fetch Scripts via download_and_verify]
    Fetch --> Verify{SHA-256 Matches Manifest?}
    Verify -- No --> Fail[Exit 1: Hash Mismatch]
    Verify -- Yes --> Run[Execute Verified Script]
    Run --> Report[Report Results to Flamingo Hub]
```

> **Key takeaway:** this repository's security posture is built around three enforced invariants — no credential retained longer than necessary, no external input trusted without validation, and no script executed without cryptographic verification against the hub's manifest. Any change to workflow files or `regsync-config.yaml` should be checked against these invariants before it is opened for review.
