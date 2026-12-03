<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771371901777-lc3cse-logo-openframe-full-dark-bg.png">
    <source media="(prefers-color-scheme: light)" srcset="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png">
    <img alt="OpenFrame" src="https://shdrojejslhgnojzkzak.supabase.co/storage/v1/object/public/public/doc-orchestrator/logos/1771372526604-k3y1w-logo-openframe-full-light-bg.png" width="400">
  </picture>
</div>

<p align="center">
  <a href="LICENSE.md"><img alt="License" src="https://img.shields.io/badge/LICENSE-FLAMINGO%20AI%20Unified%20v1.0-%23FFC109?style=for-the-badge&labelColor=white"></a>
</p>

# Registry

Registry is a configuration-driven repository in the [Flamingo](https://flamingo.run) / [OpenFrame](https://openframe.ai) ecosystem. It mirrors third-party container images into the organization's own container registry using [`regsync`](https://github.com/regclient/regclient), driven by a single declarative manifest, `regsync-config.yaml`. There is no application code, CLI, or build toolchain here — the manifest *is* the product, consumed by a scheduled sync workflow that keeps mirrored images current in the target registry.

The organization's repository graph currently records no published artifact for Registry and no upstream or downstream dependency on other repositories. Coverage of that graph is **partial** (one repository in the organization is not currently visible), so this should be read as the current indexing state rather than proof that nothing depends on it.

## Features

- **Declarative image mirroring.** A single YAML manifest (`regsync-config.yaml`) describes every third-party image to mirror, its allowed tag patterns, and its destination in the target registry.
- **`regsync`-driven synchronization.** The actual pull/push work is delegated to `regsync` (from [regclient](https://github.com/regclient/regclient)), run on a schedule against the manifest.
- **Environment-parameterized targets.** Every `target` entry is written against a `${TARGET_REGISTRY}` placeholder, expanded via `envsubst` before `regsync` runs, so no registry hostname is hardcoded into the manifest.
- **Enforced manifest conventions.** Sync entries require `type: repository` and a `semverRange` floor, Alpine-variant images are restricted to `-alpine` tags, Bitnami-origin images are sourced from `docker.io/bitnamilegacy/`, and image groups are organized under banner comments — keeping the manifest predictable and reviewable.
- **No extra toolchain required.** No `package.json`, `pom.xml`, Docker Compose stack, or bundled CLI — just Git, a YAML-aware editor, and (optionally) `regsync` and `envsubst` for local validation.

## Technology Stack

- **Configuration format:** YAML (`regsync-config.yaml`)
- **Sync engine:** [`regsync`](https://github.com/regclient/regclient), reading the manifest and performing OCI image mirroring
- **Variable expansion:** `envsubst` (GNU gettext), used to render `${TARGET_REGISTRY}` before `regsync` runs
- **Version control:** Git, with pull requests as the review mechanism

## Architecture

Registry sits inside the Flamingo/OpenFrame organization as a self-contained configuration repository rather than a library or running service. It has no recorded upstream dependencies and no repositories recorded as consuming it in the current graph snapshot (coverage: partial).

```mermaid
flowchart LR
    Flamingo["Flamingo Platform"] --> OpenFrame["OpenFrame"]
    OpenFrame --> Registry["Registry (this repository)"]
    Registry --> RegsyncConfig["regsync-config.yaml"]
    RegsyncConfig --> Regsync["regsync (regclient)"]
    Regsync --> TargetRegistry["Target Container Registry"]
```

## Quick Start

Registry has no build system of its own — working with it means editing and validating `regsync-config.yaml`.

1. **Clone the repository.**

```bash
git clone https://github.com/flamingo-stack/registry.git
cd registry
```

2. **Confirm your tools are installed.**

```bash
git --version
envsubst --version
regsync version
```

3. **Validate the manifest is well-formed YAML.**

```bash
python3 -c "import yaml, sys; yaml.safe_load(open('regsync-config.yaml'))" && echo "YAML is valid"
```

4. **Render the manifest with your target registry and dry-run it.**

```bash
export TARGET_REGISTRY="your-registry-host.example"
envsubst < regsync-config.yaml > /tmp/regsync-config.rendered.yaml
regsync check -c /tmp/regsync-config.rendered.yaml
```

Every sync entry must declare `type: repository` and a `semverRange` floor, and every `target` field must begin with the `${TARGET_REGISTRY}` placeholder rather than a hardcoded hostname. See the [Prerequisites](./docs/getting-started/prerequisites.md) guide for the full environment setup, required accounts, and manifest conventions before opening a pull request.

## Documentation

📚 See the [Documentation](./docs/README.md) for comprehensive guides, including:

- [Introduction](./docs/getting-started/introduction.md)
- [Prerequisites](./docs/getting-started/prerequisites.md)
- [Development Overview](./docs/development/README.md)
- [Architecture](./docs/development/architecture/README.md)
- [Contributing Guidelines](./docs/development/contributing/guidelines.md)
- [Security](./docs/development/security/README.md)
- [Environment Setup](./docs/development/setup/environment.md)
- [Testing](./docs/development/testing/README.md)

Reference and diagram documentation for this repository is being built. Check back soon.

## Community and Support

Flamingo does not use GitHub Issues or GitHub Discussions. All questions, proposals, and coordination happen in the **OpenMSP Slack community**:

- Community site: [openmsp.ai](https://www.openmsp.ai/)
- Slack invite: [join the OpenMSP Slack](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)

## License

This repository is licensed under **The Flamingo AI Unified License v1.1** (© 2025 Flamingo AI, Inc. All rights reserved). See [LICENSE.md](./LICENSE.md) for complete terms, including copyleft obligations for forks and redistributions, restrictions on offering the software as a Commercial Managed Service, and licensing of bundled upstream components.

---
<div align="center">
  Built with 💛 by the <a href="https://www.flamingo.run/about"><b>flamingo</b></a> team
</div>
