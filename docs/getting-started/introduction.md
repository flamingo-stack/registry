## Introduction

### What Is Registry?

Registry is a repository within the [Flamingo](https://flamingo.run) ecosystem, the organization behind [OpenFrame](https://openframe.ai) — the unified, AI-driven platform that brings together multiple MSP (Managed Service Provider) tools into a single interface. Flamingo's mission is to replace expensive proprietary MSP software with open-source alternatives enhanced by intelligent automation: Mingo AI assists technicians, and Fae assists clients.

The repository graph currently records this repository's role as unspecified, and no upstream dependencies or downstream consumers are indexed for it. If you are evaluating what to build on top of this repository, treat that absence as incomplete information rather than confirmation that nothing depends on it — coverage of the organization's repository graph is partial.

### Key Features and Benefits

Because detailed manifests, architecture docs, and source files for this repository were not available at generation time, feature-level claims cannot be made with confidence here. What can be said, grounded in the wider Flamingo/OpenFrame context this repository belongs to:

- **Part of a consolidated MSP platform.** OpenFrame unifies tools that MSPs would otherwise juggle separately, reducing tool sprawl.
- **AI-assisted operations.** The broader platform layers AI automation (Mingo for technicians, Fae for clients) on top of the underlying open-source components.
- **Open, inspectable codebase.** As with other Flamingo repositories, the code is available for review and self-hosting under the terms described below.

### Target Audience

This repository is relevant to:

- **MSP technicians and administrators** who rely on the OpenFrame platform for day-to-day IT operations.
- **Developers and contributors** working across the Flamingo/OpenFrame codebase who need to understand how this repository fits alongside others.
- **Self-hosters and integrators** evaluating the Flamingo stack as a replacement for proprietary MSP tooling.

### Quick Overview

The diagram below reflects the current state of this repository in the organization's code graph. No upstream dependencies or downstream consumers are recorded for it at this time.

```mermaid
flowchart LR
    Flamingo["Flamingo Platform"] --> OpenFrame["OpenFrame"]
    OpenFrame --> Registry["Registry (this repository)"]
```

> **Note:** Repository ecosystem data for Registry shows no recorded upstream dependencies or downstream consumers, and graph coverage is partial — one repository in the organization is not currently visible to this one. Do not treat this as proof of isolation; it reflects the current indexing state.

### Getting Started

To continue setting up and working with this repository, see:

- [Prerequisites](./prerequisites.md) — what you need before installing or running the project.
- [Environment Setup](../development/setup/environment.md) — configuring your local development environment.
- [Architecture Overview](../development/architecture/README.md) — how the codebase is structured.
- [Contributing Guidelines](../development/contributing/guidelines.md) — how to propose and submit changes.
- [Testing](../development/testing/README.md) — how tests are organized and run.
- [Security](../development/security/README.md) — security practices and reporting.
- [Development Overview](../development/README.md) — the broader development documentation hub.

### Community and Support

Flamingo does not use GitHub Issues or GitHub Discussions for community support. All discussion, questions, and support happen in the **OpenMSP Slack community**:

- Community site: [openmsp.ai](https://www.openmsp.ai/)
- Slack invite: [join the OpenMSP Slack](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)

### License

This repository is licensed under **The Flamingo AI Unified License v1.0** (© 2025 Flamingo AI, Inc. All rights reserved), as stated in the repository's `LICENSE.md`. Key points to be aware of:

- You may use, copy, modify, self-host, and distribute the software, and you may create derivative works, provided they remain licensed under the same license.
- Forks, modifications, and redistributions — including Network Use — must carry this same license forward (copyleft obligation).
- Publishing modifications grants Flamingo AI a license to reuse those contributions.
- Offering the software as a **Commercial Managed Service** (a paid hosted/managed service whose primary value is operating the software) requires a separate commercial license from Flamingo AI.
- Certain upstream components bundled into Flamingo Software — such as Fleet, Osquery, and the MeshCentral Agent — remain under their own original licenses (MIT, Apache-2.0/GPL-2.0, and Apache-2.0 respectively) in addition to the Flamingo AI Unified License.

Refer to the repository's `LICENSE.md` for the complete terms, including warranty disclaimers, liability limits, and DMCA contact information.
