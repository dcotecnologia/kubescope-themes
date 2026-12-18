# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.4.0] - 2026-12-18

### Added

- The Material theme, a dark one with a blue-gray page and a teal accent by @danilogco

## [1.3.0] - 2026-11-25

### Changed

- The tests import nothing from `PySide6`: they use the test kit of the app, and a test keeps it so by @danilogco

## [1.2.0] - 2026-11-24

### Changed

- The macOS Dark and macOS Light themes are more opaque, with the page and the top bar at 98% instead of 90% by @danilogco

## [1.1.0] - 2026-11-20

### Changed

- The locked dependencies and the pre-commit hooks are updated by @danilogco
- The `kubescope-extension.toml` of this extension: the manifest says what is for production (`production = []`: only the manifest, `LICENSE`, `README.md` and `src`) by @danilogco

## [1.0.0] - 2026-11-20

### Added

- The color themes of KubeScope that are not Light and Dark as an extension written against the SDK only: Abyss, Dark Modern, High Contrast, Light Modern, macOS Dark and Light, Midnight, Monokai, Quiet Light, Sepia, Solarized Dark and Light, and Tomorrow Night Blue

[Unreleased]: https://github.com/dcotecnologia/kubescope-themes/compare/v1.4.0...HEAD
[1.4.0]: https://github.com/dcotecnologia/kubescope-themes/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/dcotecnologia/kubescope-themes/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/dcotecnologia/kubescope-themes/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/dcotecnologia/kubescope-themes/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/dcotecnologia/kubescope-themes/releases/tag/v1.0.0
