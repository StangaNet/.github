# StangaNet

Personal software organization — projects built for learning, experimentation, and craft.

---

## About

StangaNet is a one-person organization. Projects span tooling, automation, web development, and system programming.

Repositories are published under the Apache License 2.0. You may use, modify, and distribute the code (including commercially), provided you comply with the license terms.

---

## How things are built

**From personal challenge to AI testbed.** StangaNet started as a personal challenge: the 1.x line of the libraries was written entirely by hand, after careful research — design, implementation, tests, and packaging included. From **2.0.0** it is also a testbed for modern, AI-assisted development, using several models including locally-run ones. Every change is reviewed by the maintainer before release. Details: **[AI in StangaNet development](https://github.com/StangaNet/.github/blob/main/AI.md)**.

**Documentation is support material.** XML/API comments in the libraries, repository README files, and the documentation site **[stanganet.github.io](https://stanganet.github.io)** are produced with AI assistance. They are useful for discovery and onboarding, but they are **not** treated as the core of the organization: the libraries are. Docs may lag releases by a few days.

---

## Documentation

Official docs: **https://stanganet.github.io/**

Centralized guides and technical references for the StangaNetLib suite (and related projects). Authored with AI as described above.

---

## Libraries

.NET libraries (`net10.0` / `net11.0`; the 1.x line for `net8.0` / `net9.0` is deprecated) published to [GitHub Packages](https://github.com/orgs/StangaNet/packages). Shared CI lives in [StangaNet/.github](https://github.com/StangaNet/.github).

1.x source hand-written; 2.x developed with AI and reviewed before release; AI-assisted docs and READMEs (see [How things are built](#how-things-are-built)). The 2.x line is an experimental environment: SemVer is respected, but the libraries are not guaranteed for critical production use.

### Foundation

| Package | Description |
| --- | --- |
| [StangaNetLib.Core](https://github.com/StangaNet/StangaNetLib.Core) | Clean Architecture / DDD primitives: `Result<T>`, entities, domain events, specifications, guards, pagination. |
| [StangaNetLib.Concurrency](https://github.com/StangaNet/StangaNetLib.Concurrency) | Keyed locks, throttling, work queues, debouncing, and atomic counters. |
| [StangaNetLib.Resilience](https://github.com/StangaNet/StangaNetLib.Resilience) | Named Polly / `Microsoft.Extensions.Resilience` pipelines that surface failures as `Result<T>`. |

### Platform

| Package | Description |
| --- | --- |
| [StangaNetLib.Caching](https://github.com/StangaNet/StangaNetLib.Caching) | InMemory / Redis cache and distributed locks, cache-aside with thundering-herd protection. |
| [StangaNetLib.Storage](https://github.com/StangaNet/StangaNetLib.Storage) | Blob storage (Local, S3, Azure Blob) with streaming, pre-signed URLs, and optional Cryptography at-rest encryption. |
| [StangaNetLib.EncryptedStorage](https://github.com/StangaNet/StangaNetLib.EncryptedStorage) | Local encrypted-at-rest blobs with explicit SNEN AES-GCM API (Storage + Cryptography). |
| [StangaNetLib.Media](https://github.com/StangaNet/StangaNetLib.Media) | Image variants and WebP thumbnails, EXIF orientation, magic-byte validation before decode, and Storage-backed photo storage. |
| [StangaNetLib.Auth](https://github.com/StangaNet/StangaNetLib.Auth) | Self-hosted JWT with Argon2id, TOTP MFA, login lockout, refresh rotation, and optional Auth0 / external IdP. |
| [StangaNetLib.Observability](https://github.com/StangaNet/StangaNetLib.Observability) | Correlation IDs, request logging, ProblemDetails, ETag, security headers, and financial PII masking. |
| [StangaNetLib.Cryptography](https://github.com/StangaNet/StangaNetLib.Cryptography) | Hashing, KDF, HMAC, AES-GCM SNEN at-rest envelopes, signatures, and secure tokens. |
| [StangaNetLib.Money](https://github.com/StangaNet/StangaNetLib.Money) | Minor-unit `Money` value object with EUR-first arithmetic, allocate/split, parse/format. |
| [StangaNetLib.Tenancy](https://github.com/StangaNet/StangaNetLib.Tenancy) | Tenant resolve (header / host / path / claims) and store abstractions. |
| [StangaNetLib.FeatureFlags](https://github.com/StangaNet/StangaNetLib.FeatureFlags) | Feature flags with percentage rollout, tenant allow-lists, and live reload. |
| [StangaNetLib.Jobs](https://github.com/StangaNet/StangaNetLib.Jobs) | Background jobs — in-memory / Hangfire, idempotent enqueue, and cron materialization horizon. |
| [StangaNetLib.Recurrence](https://github.com/StangaNet/StangaNetLib.Recurrence) | Recurring calendar rules with idempotent occurrence materialization to a horizon. |
| [StangaNetLib.RequestProtection](https://github.com/StangaNet/StangaNetLib.RequestProtection) | Rate limiting (AuthLockout preset) and required idempotency keys (Caching-backed). |
| [StangaNetLib.AspNetCore](https://github.com/StangaNet/StangaNetLib.AspNetCore) | `Result` to HTTP results, with RFC 9457 ProblemDetails carrying stable error codes and correlation IDs. |
| [StangaNetLib.FileScanning](https://github.com/StangaNet/StangaNetLib.FileScanning) | Fail-closed malware scanning of uploads with ClamAV (clamd), plus EICAR and no-op scanners for tests. |
| [StangaNetLib.SchemaRegistry](https://github.com/StangaNet/StangaNetLib.SchemaRegistry) | Versioned JSON Schema validation, portable backup manifests, and registry snapshots. |
| [StangaNetLib.Backup](https://github.com/StangaNet/StangaNetLib.Backup) | Encrypted portable `.snbak` backups (SNEN + ZIP + SchemaRegistry manifest). |
| [StangaNetLib.Notifications](https://github.com/StangaNet/StangaNetLib.Notifications) | Multi-channel dispatch (email via built-in SMTP, in-app, push) with inbox, templates, and channel toggles. |
| [StangaNetLib.Search](https://github.com/StangaNet/StangaNetLib.Search) | Search abstractions with an in-memory BM25 backend and text extraction from PDF / DOCX / plain text. |
| [StangaNetLib.EventBus](https://github.com/StangaNet/StangaNetLib.EventBus) | Pub/sub event bus — InMemory and RabbitMQ, with Jobs integration. |

### Domain

| Package | Description |
| --- | --- |
| [StangaNetLib.Gdpr](https://github.com/StangaNet/StangaNetLib.Gdpr) | Consent, DSAR, objection/restriction, breach audit, and AES-GCM pseudonymization. |
| [StangaNetLib.ContentFlow](https://github.com/StangaNet/StangaNetLib.ContentFlow) | Content lifecycle state machine (Draft → Published) with scheduling and audit trail. |

---

## Philosophy

- Prefer simplicity over complexity
- Build things that last
- Invest the careful work in the libraries; keep docs helpful but secondary
- Ship when it is ready, not before

---

## License

All StangaNet projects use the **Apache License 2.0** unless a repository states otherwise.

Full license: https://github.com/StangaNet/.github/blob/main/LICENSE

---

## Contact

Use GitHub Issues or Discussions on the relevant repository.  
For security issues, use [GitHub Private Vulnerability Reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability).
