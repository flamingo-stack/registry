# Development

This section is the entry point for everyone contributing code, configuration, or documentation to the Registry repository (`flamingo-stack/registry`). It gathers environment setup, architecture notes, contribution guidelines, testing practices, and security guidance into one place so you don't have to hunt across the repository for them.

> **Note:** The repository graph currently records this repository's role as unknown and shows no upstream dependencies or downstream consumers with full confidence — index coverage is partial, so an empty list here does not prove isolation. Treat this page as a map to the development docs rather than a definitive architecture statement; consult `./architecture/README.md` for what is actually known.

## Overview

The Development documentation set is organized so you can move from "I just cloned this" to "I understand how to work on this safely and ship a change" in a predictable order:

1. Confirm you have the right tools installed (see prerequisites).
2. Set up your local environment for this repository.
3. Understand how the pieces of Registry fit together.
4. Follow the contribution workflow when making changes.
5. Run and extend the test suite before opening a change.
6. Apply the security practices expected of any change in this codebase.

Each of those steps has its own document, linked below. This page does not duplicate their content — it tells you what each one covers and in what order to read them.

```mermaid
flowchart LR
  Prereq[Prerequisites] --> Env[Environment Setup]
  Env --> Arch[Architecture]
  Arch --> Contrib[Contributing Guidelines]
  Contrib --> Test[Testing]
  Contrib --> Sec[Security]
```

## Quick Navigation

| Step | Document | What It Covers |
|------|----------|-----------------|
| 0 | [Introduction](../getting-started/introduction.md) | What Registry is and how it fits the broader Flamingo / OpenFrame platform |
| 1 | [Prerequisites](../getting-started/prerequisites.md) | Tools, accounts, and runtime versions you need before you start developing |
| 2 | [Environment Setup](./setup/environment.md) | Configuring your local development environment for this repository |
| 3 | [Architecture](./architecture/README.md) | How the repository's components relate to one another |
| 4 | [Contributing Guidelines](./contributing/guidelines.md) | The expected workflow for proposing, reviewing, and merging changes |
| 5 | [Testing](./testing/README.md) | How to run and write tests for this repository |
| 6 | [Security](./security/README.md) | Security practices and expectations for contributions |

## Where To Start

If you are new to this repository, start with [Introduction](../getting-started/introduction.md) to understand Registry's place in the Flamingo and OpenFrame ecosystem, then work through [Prerequisites](../getting-started/prerequisites.md) and [Environment Setup](./setup/environment.md) before touching any code.

If you already have a working environment and just need to understand how to structure a change, go directly to [Architecture](./architecture/README.md) followed by [Contributing Guidelines](./contributing/guidelines.md).

If you are preparing a pull request, review [Testing](./testing/README.md) and [Security](./security/README.md) before submitting it — both describe expectations that are checked as part of getting a change merged.

## Getting Help

This project does not use GitHub Issues or GitHub Discussions for coordination. Development questions, proposals, and discussion happen in the OpenMSP Slack community:

- OpenMSP community site: [https://www.openmsp.ai/](https://www.openmsp.ai/)
- Slack invite: [https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA](https://join.slack.com/t/openmsp/shared_invite/zt-36bl7mx0h-3~U2nFH6nqHqoTPXMaHEHA)

For code-level changes, pull requests against this repository are still the mechanism for review:

- Pull requests: [https://github.com/flamingo-stack/registry/pulls](https://github.com/flamingo-stack/registry/pulls)

> Avoid opening GitHub Issues for support or design discussion — use the Slack community instead. Pull requests remain the correct channel for proposing and reviewing actual code changes.
