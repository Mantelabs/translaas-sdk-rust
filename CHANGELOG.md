# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.0] - 2027-01-01

### Changed

- MSRV raised to **1.88**. `icu_plurals` **2.3.0** pulls ICU4X 2.3 crates that `url` also links, and those crates require Rust 1.88.

## [0.4.1] - 2026-09-30

### Changed

- Offline cache `get_entry` selects CLDR cardinal plural forms for `(n, lang)` via ICU4X (`icu_plurals` / `icu_locale` **2.2.0** compiled data) instead of the English-like `n == 1` heuristic. Missing selected forms still fall back to `other`. Live HTTP `get_entry` is unchanged (the server still applies locale rules from query `n`).
- Feature `offline` now depends on `icu_plurals` and `icu_locale` (Unicode-3.0). HTTP-only builds (`default-features = false` without `offline`) do not link plural data.


## [0.4.0] - 2026-09-16

### Added

- `ClientBuilder::default_language` and `ClientBuilder::accept_invalid_certs` (dev-only TLS for local Docker).
- `ClientBuilder::build_service()` and crate-root re-exports (`ClientBuilder`, `Service`, `TOptions`) when the `service` feature is on.
- `Service::t(group, entry)` and `Service::t_lang(group, entry, lang)` for the getting-started path.
- `Service::t_params(group, entry, extras)` for named `{placeholders}` and/or plural `{N}`. Language is optional (`default_language` / resolver, or `TParams::lang`).
- `translaas::blocking` (`features = ["blocking"]`): sync `t` / `t_lang` / `t_params` / `t_with` and `get_entry` without a consumer Tokio runtime. Calling these APIs from an async runtime returns `client::Error::BlockingInAsyncContext` (#57).
- `translaas::axum::add_translaas` / `add_translaas_from_env`: one-call Axum installer analogue of .NET `AddTranslaas` (#58). Builds `Client` + `Service`, installs request-language middleware, and does not take over `Router::with_state`.

### Changed

- **Breaking:** `Service::new` now takes only the client. Use `Service::with_options` for a custom `LanguageResolver`.
- **Breaking:** `Service::t(..., TOptions)` is renamed to `Service::t_with`.
- **Breaking:** connect/TLS/DNS failures are `Error::Transport`, not `ApiError` with status 400. Timeouts remain 408-shaped `Api`.
- Default Cargo features are now `cache` **and** `service` (`offline` and `axum` stay opt-in). Use `default-features = false` for a client-only build.
- Optional `zip` dependency (offline feature) bumped from **0.6** to **8** (`zip-rs/zip2`).
- First stable crates.io release: drop the `-beta` pre-release suffix.

## [0.4.0-beta] - 2026-08-02

### Changed

- MSRV raised to **1.86** (crates.io dependencies now require edition 2024 and ICU 2.2 / Rust ≥ 1.86).

### Added

- `cachefile::parse_offline_zip`, `resolve_project_key`, and `OfflineBundle` for offline ZIP bundle parsing (HTTP spec §7.6).
- `FileProvider::import_offline_bundle` to seed on-disk cache from ZIP bytes.
- `SyncService::sync_from_offline_zip` to download and import an offline ZIP in one call.
- Tag-driven release workflow (`release.yml`), crates.io publish, maintainer release scripts, and pinned install docs (#16).
- Live API integration tests under `tests/integration/` (env-gated via `TRANSLAAS_API_KEY`, `integration` Cargo feature) (#14).
- `make test-integration` target and optional `integration.yml` GitHub Actions workflow for manual runs.
- `translaas::axum`: optional Axum middleware, request language provider, and `Translaas`
  extractor (#13). README documents XSS posture (translations are not HTML-escaped).
- Axum integration tests (Go `web` parity for query/Accept-Language/cookie sources,
  middleware injection, explicit lang bypass, prepend isolation).
- `translaas::service`: convenience `t()` API with `LanguageResolver`, built-in language
  providers (`DefaultLanguageProvider`, `ContextLanguageProvider`, `AcceptLanguageProvider`),
  `LanguageContext`, and `with_prepended_providers` (#12).
- Service integration tests (Go-parity mock matrix for resolver order, explicit lang bypass,
  option forwarding, prepend).
- `translaas::cachefile::SyncService`: offline cache synchronization with inner
  client, language filter, sync-all partial aggregation, optional background sync
  (`start_background_sync` / `stop_background_sync`), and `SyncCallbacks` hooks (#11).
- `translaas::cachefile::OfflineCacheOptions`: umbrella offline config with
  `caching_options()` bridge to `CachingOptions`.
- Sync service integration tests (Go-parity mock matrix, FileProvider round-trip,
  background cancel/stop).
- `translaas::cachefile::CachingClient`: offline decorator with `CacheFirst`, `ApiFirst`, and
  `CacheOnly` fallback modes; offline plural + placeholder resolution; group cache warm after
  API entry reads; `OfflineStubClient` for keyless `CacheOnly` (#10).
- CachingClient integration tests (mock + FileProvider, fault injection, concurrent reads).
- `translaas::cachefile::HybridProvider`: expirable LRU memory L1 over any L2
  `Provider` with promotion on read, dual-write on save, warmup, and stats (#9).
  L1 uses the `lru` crate with explicit TTL; `moka` and `quick_cache` were
  evaluated (documented on `HybridProvider`).
- Hybrid provider integration tests (promotion, TTL, LRU, concurrency, FileProvider).
- `translaas::cachefile`: `FileProvider` on-disk offline cache with JSON wrappers,
  root `manifest.json`, path sanitization, atomic `*.tmp` writes, expiration-as-miss,
  and corrupt JSON → `OfflineCacheError` (#8).
- Offline file provider integration tests (round-trip, expiry, manifest fallbacks).
- `translaas::client`: in-memory cache integration via `CacheMode`, `cache_ttl`, and
  injectable `MemoryProvider` on `ClientBuilder`; read methods honor the Go/.NET mode
  matrix; 304 responses fall back to cache without poisoning (#7).
- Wiremock cache integration tests (hit/miss, 304, TTL expiry, validate passthrough).
- `translaas::cache`: `CacheMode`, byte-identical `KeyBuilder` keys, typed `Provider`
  trait, and thread-safe `MemoryProvider` with absolute/sliding TTL, LRU eviction,
  and optional statistics (#6).
- Golden cache key fixtures under `testdata/cache_keys.json` (aligned with Go SDK).
- `translaas::client`: `TranslaasClient` trait plus `get_group`, `get_project`,
  `get_project_locales`, `get_offline_cache`, `report_missing_keys`, and
  `validate_api_key`; `ClientBuilder::build_with_resolved_project` for single-project
  API keys (#5).
- Wiremock integration tests for JSON read/write endpoints, offline ZIP metadata,
  bootstrap, and trait delegation.
- `translaas::client`: `ClientBuilder` / `Client` with `reqwest` + `rustls`, options
  validation, and async `get_entry` for `GET /sdk/v1/translations/text` (200 / 204 /
  304, `ApiError` envelope, timeout → 408) (#4).
- Wiremock integration tests for client success, error, and timeout paths.
- Internal `http` module (crate-private): base URL join/validation, request DTO query
  encoding, extra-parameter merge, and capital-`N` plural injection for client use in #4.
- Golden URL/query fixture `testdata/urls.json` aligned with Go `internal/httpx`.
- `translaas::models` module: typed errors, `RequestContext`, request/response DTOs,
  dual-shape `TranslationGroup`, flexible `TranslationProject`, plural categories,
  language code constants, and API key validation helpers.
- Golden JSON fixtures under `testdata/` for models parity with Go/.NET SDKs.

### Added (foundation)

- Repository foundation: crate layout, features map, rustfmt/clippy, justfile,
  GitHub Actions CI (Ubuntu + Windows), and contributor docs.
