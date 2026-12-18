# Governance

## Overview

StangaNet is a personal organization with a single maintainer.
Technical, directional, and operational decisions are made by that maintainer.

**Library code** of the 1.x line was hand-written following research and personal development.
From **2.0.0**, library code is developed together with several AI models (cloud and locally-run); the maintainer reviews every change before a release and remains responsible for it.
**Documentation** (in-code docs, READMEs, and [stanganet.github.io](https://stanganet.github.io)) is produced with AI assistance.
See [AI.md](./AI.md) for the full policy.

## Roles

| Role | Who | Responsibilities |
| --- | --- | --- |
| Maintainer | Organization owner (`stangherlin-enrico`) | Releases, code ownership, all decisions |

There are no external maintainers, committers, or governance committees.
A `maintainers` team may be created for future structure; currently it contains only the owner.

## Technical controls

No branch rulesets are active. Changes, including those written by AI models, may be committed directly to `main`; review happens before each release is published.

Wiki is disabled on all repositories.
Discussions are enabled **only** on the `.github` repository.

## Decision making

Changes are decided by the maintainer. There is no voting process.

Community feedback via Issues and Discussions (on `.github`) is welcome but does not imply a commitment to act on it.

## Contributions

External pull requests are **not** accepted. Repositories are published for reference and learning.

See [CONTRIBUTING.md](./CONTRIBUTING.md).

## Licensing

Default license: **Apache License 2.0**. Individual repositories may document exceptions in their own `LICENSE` file.
See [LICENSE](./LICENSE).
