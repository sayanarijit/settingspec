# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.1](https://github.com/sayanarijit/settingspec/compare/v0.10.0...v0.10.1) - 2026-12-04

### Added

- *(post-quantum)* add support for post quntum secrets

### Fixed

- *(readme)* typo and cleanup

### Other

- *(doc)* include basic usage example
- *(readme)* add direct download link
- *(readme)* fix decryption key example
- *(readme)* fix links
- *(readme)* fix image link
- *(readme)* promo

## [0.10.0](https://github.com/sayanarijit/settingspec/compare/v0.9.0...v0.10.0) - 2026-10-28

### Fixed

- *(env)* [**breaking**] env resolution should not fall back on default declaration

## [0.9.0](https://github.com/sayanarijit/settingspec/compare/v0.8.0...v0.9.0) - 2026-10-28

### Added

- *(validate)* validate exporting settings
- *(env)* consistent use of env and restricted fallbacks
- *(resolution)* [**breaking**] lazy load env vars and export union types

### Fixed

- *(env)* disallow env directive in static files when resolve=false

### Other

- *(deps)* update deps
- Revert "fix(env): disallow env directive in static files when resolve=false"
- *(readme)* consistent logo

## [0.8.0](https://github.com/sayanarijit/settingspec/compare/v0.7.0...v0.8.0) - 2026-09-30

### Added

- *(cli)* generate autocompletions and display colors

### Fixed

- *(cli)* fix typo
- *(readme)* fix typo
- *(readme)* fix readme

### Other

- *(readme)* add installation guide

## [0.7.0](https://github.com/sayanarijit/settingspec/compare/v0.6.0...v0.7.0) - 2026-09-28

### Added

- *(lang)* add more export target languages
- *(_)* [**breaking**] new syntax: `<key>._.<env>.<directive> = <value>`

## [0.6.0](https://github.com/sayanarijit/settingspec/compare/v0.5.1...v0.6.0) - 2026-09-27

### Added

- *(clean)* add subcommand `clean` for easy cleanup

### Other

- *(readme)* fix agebox doc

## [0.5.1](https://github.com/sayanarijit/settingspec/compare/v0.5.0...v0.5.1) - 2026-09-27

### Added

- *(watch)* cleanup exported files after watch exits

## [0.5.0](https://github.com/sayanarijit/settingspec/compare/v0.4.0...v0.5.0) - 2026-09-26

### Added

- *(watch)* subcommand to watch spec and trigger changes

### Other

- readme changes

## [0.4.0](https://github.com/sayanarijit/settingspec/compare/v0.3.0...v0.4.0) - 2026-09-26

### Added

- *(enc)* allow age encrypted envfile

## [0.3.0](https://github.com/sayanarijit/settingspec/compare/v0.2.0...v0.3.0) - 2026-09-26

### Added

- *(reserved keywords)* profile options as reserved keywords

## [0.2.0](https://github.com/sayanarijit/settingspec/compare/v0.1.2...v0.2.0) - 2026-09-26

### Fixed

- *(root)* Fix resolving project root in nested directories

## [0.1.2](https://github.com/sayanarijit/settingspec/compare/v0.1.1...v0.1.2) - 2026-09-25

### Fixed

- *(mode)* fix export file mode

## [0.1.1](https://github.com/sayanarijit/settingspec/compare/v0.1.0...v0.1.1) - 2026-09-25

### Other

- remove docker reference
