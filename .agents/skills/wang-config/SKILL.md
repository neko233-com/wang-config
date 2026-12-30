---
name: wang-config
description: "Validate typed flat configuration layers and redacted diagnostics."
---

<!-- wang-library-agent-skill:v1 -->
# wang-config

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-config`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `55b894841eb91a2a8b9e1913753aae7ad5d98838` (reviewed source, not a release tag).
- Catalog source evidence: `c9208271492d8df9824ce457b7a2fd3938e45d8e` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Config = { git = "https://github.com/neko233-com/wang-config", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Config;`. Do not silently update an existing lock.

## Choose the API

`FromJsonText`, `SelectEnvironment`, `StringRule`, `Int32Rule`, `MergeValidated`, `ValidateSchema`

- Supply explicit environment snapshot and allowlist; validate each layer before merge so overridden bad values remain errors. Use RedactedValues for diagnostics.

## Boundaries

- Flat bounded inputs only; no OS environment access, secret logging or nested arbitrary formats.

## Local validation

- Canonical source migration: CWANG=0 strict ownership check and Mac primary development VM 12/12 actual (compiler b7c9c8a64b3e; pre-release). Historical platform receipts remain separately scoped.

- Start with `wang check .`; run only the affected existing test group(s): `tests/Config.test.wang`, `tests/Schema.test.wang`.
- Example from repo root: `wang test tests/Config.test.wang --strict -j 1` and `wang test tests/Config.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
