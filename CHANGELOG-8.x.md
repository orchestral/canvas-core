# Changes for 8.x

This changelog references the relevant changes (bug and security fixes) done to `orchestra/canvas-core`.

## 8.11.0

Released: 2026-03-06

### Changes

* Add Actions classes from `orchestra/workbench`.
* Update `orchestra/sidekick` dependencies.

## 8.10.2

Released: 2023-12-28

### Changes

* Utilise `Illuminate\Filesystem\join_paths()` function.

## 8.10.1

Released: 2023-11-27

### Changes

* Utilise PHP Attributes feature.

## 8.10.0

Released: 2023-10-16

### Changes

* Simplify `require-dev` dependencies to allow the latest versions.
* Improves test coverage.

## 8.9.0

Released: 2023-10-03

### Added

* Added support for `Illuminate\Console\MigrationGeneratorCommand`.

## 8.8.0

Released: 2023-10-03

### Changes

* Convert from using Symfony Console to `Illuminate\Console\GeneratorCommand`.

## 8.7.0

Released: 2023-09-18

### Added

* Added support for `Illuminate\Console\Concerns\PromptsForMissingInput`.
* Add compatibility for `possibleModels()` and `possibleEvents()`.

## 8.6.0

Released: 2023-09-12

### Added

* Added `generatingCode()` method.

## 8.5.0

Released: 2023-09-12

### Changes

* Major refactor

## 8.4.2

Released: 2023-08-22

### Fixes

* Handles when `generators` is set to `null` instead of `array`.

## 8.4.1

Released: 2023-08-21

### Changes

* Avoid package to be installed with `orchestra/testbench-core:<8.2.0`.

## 8.4.0

Released: 2023-08-19

### Changes

* Added `factoryNamespace()` and `seederNamespace()` to `Orchestra\Canvas\Core\Presets\Preset` class.
* Rename default `database/seeds` path to `database/seeders`.

## 8.3.0

Released: 2023-08-16

### Added

* Added support for `Illuminate\Console\Concerns\CreatesMatchingTest`
* Added new `Orchestra\Canvas\Core\Contracts\GeneratesCodeListener::afterCodeHasBeenGenerated()` method.

## 8.2.0

Released: 2023-08-15

### Added

* Support `laravel/prompts`.

## 8.1.1

Released: 2023-03-30

### Fixes

* Fixes compatibility with Testbench Core 8.1.0.

## 8.1.0

Released: 2023-03-16

### Added

* Added support for Laravel Command View Components.

## 8.0.0

Released: 2023-02-14

### Changes

* Update support for Laravel Framework `v10`.
* Improves PHP native type declarations.
