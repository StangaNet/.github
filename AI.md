# AI in StangaNet development

This page describes how AI is used to build StangaNet projects, and what that means for anyone using them.

## Background

StangaNet started as a personal challenge: designing, writing, testing, and packaging a full suite of .NET libraries alone, after careful research. The **1.x line** (`net8.0` / `net9.0`, now frozen and deprecated) is the result of that challenge and was **written entirely by hand**.

The challenge has been met. From **2.0.0** onward, StangaNet is also a **testbed for modern, AI-assisted development**.

## What changes from 2.0.0

| Line | Library source | Documentation |
| --- | --- | --- |
| **1.x** (`net8.0` / `net9.0`, frozen) | Written by hand | AI-assisted |
| **2.x and later** (`net10.0` / `net11.0`) | Developed by the maintainer **together with AI models** | AI-assisted |

"Documentation" covers XML/API comments, repository README files, and [stanganet.github.io](https://stanganet.github.io).

## Models

Several AI models are used, both **cloud-hosted** and **run locally** on the maintainer's own machine. The set changes as models evolve, so no specific list is published here. Trying different models and workflows is part of the point of the 2.x line.

## Review and responsibility

- AI models may write and commit code, including directly to `main`.
- The maintainer **reviews every change before a release is published**.
- Responsibility for released code stays with the maintainer, whoever (or whatever) wrote it.

## What this means for users

- 2.x libraries are an **experimental, test environment** for AI-assisted development.
- **Semantic Versioning is still respected**: no breaking changes in minor or patch releases.
- The libraries are **not guaranteed for critical production use**. As stated in the [Apache License 2.0](./LICENSE), they are provided "as is", without warranties of any kind.

## Related

- [Governance](./GOVERNANCE.md)
- [Contributing](./CONTRIBUTING.md)
- [Security policy](./SECURITY.md)
