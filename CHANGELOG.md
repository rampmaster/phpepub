CHANGELOG
=========

## Rev. 1.2.1 (2026-12-19)
### Fixed
- Fixed uninitialized typed property `$buildDir` in `Azw3IntegrationTest::tearDown()` when `ebook-convert` is unavailable and PHPUnit 11 runs `tearDown()` after `markTestSkipped()`.

## Rev. 1.2.0 (2026-12-19)
### Added
- Added compatibility with Symfony 8.x (`^7.4 || ^8.0`) for `symfony/uid`, `symfony/console`, `symfony/filesystem`, and `symfony/process` while preserving backward compatibility with Symfony 7.4 LTS and PHP 8.2–8.5.
- Updated GitHub Actions CI workflow (`.github/workflows/ci.yml`) with minimal `contents: read` permissions, modern Actions (`actions/checkout@v7`, `shivammathur/setup-php@v2`, `actions/cache@v6`, `actions/upload-artifact@v7`), and a combined PHP × Symfony matrix (Symfony 7.4 on PHP 8.2–8.5 and Symfony 8.x on PHP 8.4–8.5).

### Changed
- Updated development tooling in `require-dev`: `phpstan/phpstan` (`^2.1`), `phpunit/phpunit` (`^10.5 || ^11.5`), `squizlabs/php_codesniffer` (`^3.13.6 || ^4.0.2`), and `slevomat/coding-standard` (`^8.22`).
- Migrated `@dataProvider` annotation in `EpubCheckIntegrationTest` to the PHP 8 `#[DataProvider]` attribute.
- Cleaned up obsolete entries from `phpstan-baseline.neon`.

### Fixed
- Removed PHP 8.5 deprecated calls to `curl_close()` in `FileHelper` and `imagedestroy()` in `ImageHelper` and `docs/examples/02-advanced.php`.
- Fixed `CURLOPT_HEADER` boolean type in `FileHelper`, `tempnam()` return-value check in `ZipContainer`, integer casting for GD image dimensions in `ImageHelper`, and `@param bool` PHPDocs in `ContentProcessor`.
- Fixed PHPDoc `@var` annotations and allowed multiple metadata properties with the same name (e.g., `schema:accessMode`).

## Rev. 1.1.0 (2026-01-29)
- Internal refactoring of `ContentProcessor`, `EPub`, and OPF `Metadata` along with PHPStan baseline cleanup.

## Rev. 1.0.0
Initial release
