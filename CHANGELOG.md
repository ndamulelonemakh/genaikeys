# Changelog

All notable changes to this project will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0rc6] - 2026-12-22

### Security
- Require `certifi` 2026.10.19 or later. Versions before 2026.10.18 trust a root CA whose intermediate CA keys are compromised (GHSA-6q48-6c7w-9gw2, CRITICAL). Version 2026.10.19 restores the related root CAs that are not affected.
- Raise the minimum `cryptography` version to 50.0.2. Older versions have known HIGH severity advisories, including CVE-2026-69247, CVE-2026-69249 and CVE-2026-26007, or bundle an affected OpenSSL version.
- Raise the minimum `pydantic-settings` version to 2.16.3 (CVE-2026-58203 and a related symlink fix in the default secrets source).

## [0.1.0rc5] - 2026-04-20

### Added
- `genaikeys` CLI with a `fill` subcommand that populates `.env` / `.env.example` files from a vault, e.g. `genaikeys fill .env --keyvault https://my-kv.vault.azure.net`. Supports `--backend {azure,aws,gcp}`, `--overwrite`, `--dry-run`, `--strict`, and `--output` (#1).
- `genaikeys push` subcommand — inverse of `fill` — uploads values from a local `.env` file into the configured vault. Skips existing secrets by default; supports `--overwrite`, `--only`, and `--dry-run`. Backed by a new `SecretManagerPlugin.set_secret` hook and `GenAIKeys.put(name, value)` (#1).
- Async API: `await sk.aget(name)`, `await sk.aget_many(names)`, and `async with GenAIKeys(...) as sk:` (#11). Implemented via `asyncio.to_thread`; cache hits short-circuit without a thread hop, and uncached async fetches are bounded to 32 concurrent backend calls per event loop. Cache is shared between sync and async access.
- Bulk fetch: `sk.get_many([...])` returns a `dict[str, str]` and uses cached values where available (#13).
- Optional environment-variable fallback: `GenAIKeys(..., fallback_env=True)` (also on every factory). When the backend lookup raises, the matching `os.environ` entry is returned. Logs a `WARNING` when the fallback is used so the masking is observable (#14).
- Context manager protocol on `GenAIKeys`: `with GenAIKeys.azure() as sk: ...` automatically clears cached secrets on exit (#9).
- Stronger redaction: the cache and the built-in backends log only the type of a backend exception, not its message (#10). The CLI still logs the message at `DEBUG` level.
- Regression test asserting per-instance cache isolation across backends.

### Changed
- **BREAKING:** `GenAIKeys` is no longer a singleton. Each call to `GenAIKeys(...)` (and the `azure()`/`aws()`/`gcp()`/`backend()` factories) now returns a fresh instance with its own private cache. This eliminates the cross-backend cache collision where a second `GenAIKeys.aws()` call would return the cached value of an earlier `GenAIKeys.azure()` call for the same secret name (#12, #15).
- `SingletonMeta` is no longer exported from the package.

### Removed
- `SingletonMeta` metaclass on `GenAIKeys`.
- `del os.environ[secret_name]` call inside `invalidate_cache`. Clearing one cached secret no longer deletes the environment variable with the same name.

## [0.1.0rc4] - 2026-04-20

README changes only.

## [0.1.0rc3] - 2026-04-20

Earlier versions of this changelog listed these changes under 0.1.0 and 1.0.0. Neither version was published.

### Added
- Attribute, dictionary and membership access: `sk.OPENAI_API_KEY`, `sk["OPENAI_API_KEY"]`, and `"OPENAI_API_KEY" in sk`
- `GenAIKeys.backend(name)` loads custom backends from the `genaikeys.backends` entry point group
- `profile_name` option on `GenAIKeys.aws()`
- `enable_logging()` and `disable_logging()`
- `GenAIKeys` refuses pickle and copy, so cached secrets are not serialized by accident
- Unit test suite covering caching, singleton, thread-safety, and the cloud factory methods
- CI workflow (`.github/workflows/ci.yml`)
- `ruff format --check` enforcement in CI pipeline
- `SECURITY.md` with responsible disclosure policy
- `CODE_OF_CONDUCT.md` (Contributor Covenant v2.1)
- GitHub issue templates (bug report, feature request) and PR template
- `.github/CODEOWNERS` for automated review assignment
- `.github/dependabot.yml` for automated dependency updates
- `.pre-commit-config.yaml` with ruff lint and ruff format
- `tox.ini` for multi-Python testing (3.11, 3.12, 3.13)
- Coverage threshold (80%)
- `.vscode/settings.json` with format-on-save and ruff integration
- `docs/` folder with configuration guide and custom backend documentation

### Changed
- **BREAKING:** Renamed `SecretKeeper` to `GenAIKeys`.
- **BREAKING:** Dropped support for Python 3.10.
- Publish workflow now requires tests to pass before building

### Fixed
- Azure backend no longer fails on import. It imported a module that did not exist.
- The `aws`, `gcp` and `all` extras now install the cloud SDKs.
- Typo `MANGED_IDENTITY_CLIENT_ID` → `MANAGED_IDENTITY_CLIENT_ID`
- `get_secret` no longer leaks secret values into `os.environ`
- GCP module replaced `print()` error output with proper `logging`

## [0.0.1rc2] - 2024-11-23

README changes only.

## [0.0.1rc1] - 2024-11-23

First published prerelease.

### Added
- Azure Key Vault, AWS Secrets Manager, and Google Secret Manager backends. The Azure backend does not work in this version (fixed in 0.1.0rc3).
- In-memory caching with configurable TTL and thread-safe invalidation
- Singleton `SecretKeeper` with convenience methods for OpenAI, Anthropic, and Gemini
- Extensible `SecretManagerPlugin` base class for custom backends
