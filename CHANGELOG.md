# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

*

### Changed

* Migrated from Conan 1 to Conan 2 - updated generators, CMake integration, and CI workflow
* Python release candidate removed from the continuous integration pipeline
* Latest version of the checkout action in the CI workflows
* Titles in the steps of the CI workflows
* Python 3.13, 3.14 and 3.15 in the continuous integration pipeline
* Line endings of the files normalized to LF

### Fixed

*

## [0.4.7] - 2022-11-29

### Fixed

* Support for relative file paths in Windows

## [0.4.6] - 2022-11-29

### Changed

* New long description support in `setup.py`
* Better size error diagnostics

## [0.4.5] - 2022-11-29

### Fixed

* Python distribution using only `sdist`

## [0.4.4] - 2022-11-29

### Added

* Initial deploy support on GitHub Actions

## [0.4.3] - 2022-11-29

### Fixed

* Issue with version number

## [0.4.2] - 2022-11-29

### Fixed

* Dimensions check to blend entry points - [#5](https://github.com/hivesolutions/pconvert/issues/5)
