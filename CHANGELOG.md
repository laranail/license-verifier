# Changelog

All notable changes to `laranail/license-verifier` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.
- **The grace period never applied when the cache store serializes values with
  `cache.serializable_classes` restricted.** `LicenseManager` cached its last good result as
  `['result' => VerificationResult, 'at' => int]`, a PHP object. Laravel 13 unserializes only the
  classes listed in `cache.serializable_classes` (default `false`), so under Redis, the database
  store or a serializing array store the entry came back as `__PHP_Incomplete_Class`, was read as
  a miss, and an unreachable licence server locked the install out at once instead of serving
  `Grace` for `grace_period_days`. A fresh entry was ignored the same way, so every check went to
  the network. The entry is now plain data (`VerificationResult::toArray()` plus `raw`, and `at`),
  rebuilt into a `VerificationResult` on read. An entry that does not rebuild -- the old object
  format, an unknown status, a missing field -- counts as a miss, so the first check after
  upgrading goes to the licence server once. Applications that allow-listed `VerificationResult`
  and `LicenseStatus` in `cache.serializable_classes` as a workaround can remove them.

- **`laranail::license-verifier.watch --cycles=` looped forever**, including in a non-interactive
  run. `--cycles=` and `--cycles=abc` both reach `(int)` and become `0`; the loop breaks on
  `++$count === $cycles` with `$count` starting at 1, so `0` never matches. The `null` guard above
  it that returns early in a non-interactive run did not fire either, because `0` is not `null` --
  so a CI invocation with a mistyped value hung instead of printing one snapshot and exiting.

- **`laranail::license-verifier.reminder skip --days=` skipped for zero days**, i.e. did not skip.
  `ReminderManager::skip()` falls back to `reminder.default_skip_days` on `null`, and `(int) ''` is
  `0`, which is not `null` -- so the fallback was bypassed and the reminder was written as already
  expired. A mistyped `--days=3x` did the same.

  Both were the same defect: the guard in front of each cast tested for `null`, which is what an
  **absent** option returns, while an option written without a value arrives as `''`. Both now use
  `intOption()` from `laranail/package-tools`, which reports empty and non-numeric alike as absent.

- **Five commands ignored the configured licence key when the argument was empty.**
  `activate`, `deactivate`, `info`, `refresh` and `validate` each resolved the key as
  `$this->argument('key') ?? config('license-verifier.license_key')`. `??` substitutes for `null`,
  which is what an OMITTED argument gives; `artisan … ""` gives `''`, which is not null, so the
  empty string won and the command ran against no key at all. They now use `strArgOrNull()`.

### Changed

- Test credentials are generated at run time with `TestCredentials` instead of being written into
  the tests, and `tests/Architecture/NoLiteralCredentialsTest.php` fails the suite on any literal
  credential left behind, so secret scanning has nothing to report. A second test there keeps
  every generated credential's purpose a single plain word, because secret scanning reads a
  compound purpose as the password itself. The `laranail/package-tools` floor is now `^0.1.10`,
  the first release shipping that check.

- `laravel/framework ^13.0` is now declared in `require`. `src/` uses `Dispatchable` from `Illuminate\Foundation`, which no `illuminate/*` component ships, so the dependency only arrived through the host application.
- **The opt-in API's health route is named `laranail-license-verifier.health`**, was
  `license-verifier.health`. Route names share one flat registry with the host and every other
  package. The URL (`GET {prefix}/health`) is unchanged. Requires `laranail/package-tools`
  `^0.1.3` for `hasDeprecatedRouteNames()`.
- The base `Commands\Command` applies `laranail/package-tools`' `Commands\Concerns\ReadsOptions`,
  so every command in this package has the normalising option accessors.

- The PHP floor is `^8.4.1`, up from `^8.4`. `laranail/package-tools` and `laranail/console`
  are `^8.4.1`, so a resolver that took the manifest at its word and pinned the platform to
  8.4.0 could not install them. Dependabot does exactly that, and had been failing on it.

### Added

- **`assertNoNullOnlyOptionGuards()` is enforced over `src/`**, with no exemptions, so the shape
  that produced all three defects above cannot return unnoticed.

### Deprecated

- The `license-verifier.health` route name. `route()` still generates the same URL, with one
  `E_USER_DEPRECATED` notice per process, until the next minor after 0.1. `Route::has()` and
  `routeIs()` do not see it; use `laranail-license-verifier.health` there.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/license-verifier/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/laranail/license-verifier/compare/v0.1.0...v0.2.0
