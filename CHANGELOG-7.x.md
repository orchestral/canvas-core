# Changes for 7.x

This changelog references the relevant changes (bug and security fixes) done to `orchestra/canvas-core`.

## 7.8.0

Released: 2026-03-06

### Changes

* Add Actions classes from `orchestra/workbench`.
* Update `orchestra/sidekick` dependencies.

## 7.7.0

Released: 2023-10-03

### Changes

* Convert from using Symfony Console to `Illuminate\Console\GeneratorCommand`.

## 7.6.0

Released: 2023-09-18

### Added

* Added support for `Illuminate\Console\Concerns\PromptsForMissingInput`.

## 7.5.0

Released: 2023-09-12

### Added

* Added `generatingCode()` method.

## 7.4.0

Released: 2023-09-12

### Changes

* Major refactor

## 7.3.1

Released: 2023-08-22

### Fixes

* Handles when `generators` is set to `null` instead of `array`.

## 7.3.0

Released: 2023-08-21

### Added

* Added new `Orchestra\Canvas\Core\Contracts\GeneratesCodeListener::afterCodeHasBeenGenerated()` method.

### Changes

* Added `factoryNamespace()` and `seederNamespace()` to `Orchestra\Canvas\Core\Presets\Preset` class.
* Rename default `database/seeds` path to `database/seeders`.
* Avoid package to be installed with `orchestra/testbench-core:<6.32.0`.

## 7.2.0

Released: 2023-01-05

### Changes

* Bump minimum Laravel Framework to v9.45.

## 7.1.0

Released: 2022-10-11

### Changes

* Draft support for PHP 8.2.

## 7.0.0

Released: 2022-02-08

### Changes

* Update support for Laravel Framework `v9`.
