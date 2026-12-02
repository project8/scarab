# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Types of changes: Added, Changed, Deprecated, Removed, Fixed, Security

## [Unreleased]


## [3.14.7] - 2026-12-02

### Fixed

- Set the singleton pointer to nullptr in the destroyer destructor.


## [3.14.6] - 2026-12-02

### Added

- Dependabot setup to check for GitHub Actions updates.

### Fixed

- Use the FindPython3 module instead of the FindPython module.


## [3.14.5] - 2026-11-30

### Fixed

- The default logger threshold (`Scarab_LOGGER_DEFAULT_THRESHOLD`) is now `eWarn` instead of `eTrace`.
  Loggers are created with this threshold, and it is the only threshold that applies to messages
  logged during static initialization, before `main_app`'s constructor or a `-v`/`-q` option lowers
  the global threshold.
- `logger`'s constructor and the initial global threshold now use the compile-time default rather
  than a hard-coded `eInfo`, which disagreed with the threshold actually given to the spdlog logger,
  so `get_threshold()` and `get_global_threshold()` could report a level that was not being applied.
- The fallback definition of `SCARAB_LOGGER_DEFAULT_THRESHOLD` in `logger.hh`, used when the macro is
  not supplied by the build, was empty and would not compile.


## [3.14.4] - 2026-09-04

### Added

- Static destruction test for indexed_factory and indexed_registrar
- Scarab_ENABLE_SANITIZERS CMake option to build the test programs with the address and UB sanitizers, and a CI job that uses it

### Changed

- Updated actions versions (actions/checkout to v7)

### Fixed

- Removed the trace logging from `indexed_factory::remove_class()`, which caused a heap-use-after-free during static destruction: `remove_class()` is called from `~indexed_registrar()`, at which point the static logger it created may already have been destroyed
- Corrected misleading comments in `indexed_factory::register_class()` claiming a local (non-static) logger was used


## [3.14.3] - 2026-08-21

### Fixed

- Boost min required version in CMake config file set to v1.70.0
- Updated spdlog tag to v1.x_p8_r2


## [3.14.2] - 2026-02-27

### Fixed

- Fixed handling of dependencies in ScarabConfig.cmake.in


## [3.14.1] - 2026-01-23

### Added

- Python cancelation tests

### Fixed

- Give hint to find spdlog during build in the cmake config file
- Set CMake policy 167 to NEW


## [3.14.0] - 2026-01-19

### Changed

- NOTE: signal_handler's constructor now requires bool argument to flag whether to use its own signal-watching thread
- Signal handling now requires a dedicated thread
- Updated GHA runners
- Removed local loggers

### Fixed

- Tied spdlog to a tag and not a branch
- Updated spdlog fork from upstream
- signal_handler signal handling functions use only approved function calls
- Check if spdlog thread pool exists before making a new one


## [3.13.4] - 2025-11-04

### Fixed

- Find spdlog dependency in ScarabConfig.cmake.in
- Set spdlog_DIR in CMakeLists.txt if Scarab has a parent directory


## [3.13.3] - 2025-10-06

### Changed

- Default threshold configurable with preprocessor macro and via CMake
- Splash screen callback added to main_app


## [3.13.2] - 2025-09-17

### Changed

- Updated CLI11 to v2.5.0

### Fixed

- Issue with CLI11 flags fixed

### Removed

- Removed the logging test directory


## [3.13.1] - 2025-09-04

### Added

- Minimum version for GCC is now enforced in PackageBuilder.cmake; minimum version is 12
- Added a changelog and GHA job to create a GH Release with the changelog information

### Fixed

- Use GCC 12 on Ubuntu 22.04 GHA runners


## [3.13.0] -- 2025-08-26

### Changed

- Logger now uses spdlog as its backend
