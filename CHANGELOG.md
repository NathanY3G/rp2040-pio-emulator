# Changelog

## Unreleased Version

### Added
- Python 3.15 to the CI build matrix.

### Changed
- Updated dependencies used for development.

### Removed
- Dropped support for Python 3.10.x.

## 0.88.0 (2026-08-28)

### Added
- Pin mapping support for SET instructions. Thanks [martinhansdk](https://github.com/martinhansdk).

### Changed
- Updated dependencies used for development.

## 0.87.0 (2026-03-10)

### Changed
- Fixed post-decrement of the index registers - they now wrap around to their maximum value. Thanks [bikeNomad](https://github.com/bikeNomad).
- Updated dependencies used for development.

## 0.86.0 (2025-10-25)

### Added
- Pin mapping support for OUT instructions
- Python 3.14 to the CI build matrix

### Changed
- Updated dependencies used for development

## 0.85.0 (2025-09-29)

### Changed
- Fixed side-set for GPIO pins 16 through to 31
- Refactored instruction decoding (part 1)
- Renamed internal `Instruction` class
- Updated dependencies used for development
- Replace deprecated fields in pyproject.toml

## 0.84.0 (2025-02-02)

### Added
- Initial support for automatically pulling/pushing data from/to the FIFOs.

### Changed
- Moved additional examples to their own [repository](https://github.com/NathanY3G/rp2040-pio-emulator-examples).
- Updated dependencies used for development.

## 0.83.0 (2024-01-21)

### Added
- Support `input_source`'s with different signatures.

### Changed
- Updated dependencies used for development.
- Updated dependencies used by examples.
- Updated dependencies used by the Jupyter Notebook example. Thanks Dependabot!

## 0.82.0 (2023-11-27)

### Added
- Options to control program wrapping. Thanks [Josverl](https://github.com/Josverl).
- Additional documentation - FAQ.
- Python 3.12 to the CI build matrix.

### Changed
- Refactored tests to be more explicit regarding program counter advance.
- Updated dependencies used for development.
- Updated dependencies used by the Jupyter Notebook example. Thanks Dependabot!

## v0.81.0 (2023-06-10)

### Added
- Additional documentation - a Tour of pioemu.

### Changed
- Fixed incorrect pin values when `input_source` was used. Thanks  [winnylourson](https://github.com/winnylourson).
- Updated dependencies used by the Jupyter Notebook example. Thanks Dependabot!

## v0.80.0 (2023-04-16)

### Added
- Support for the receive FIFO and the `PUSH` instruction. Thanks @[aaronjamt](https://github.com/aaronjamt).
- Support for the `PUSH IfFull` and `PULL IfEmpty` instruction variants.
- Additional tests.

### Changed
- Fixed reporting of FIFO contents in before state for `PUSH` and `PULL` instructions.
- Improved support for stalling the execution of instructions.
- Refactored some tests to improve consistency.
- Updates to the `README`. Thanks @[aaronjamt](https://github.com/aaronjamt).

## v0.79.0 (2023-03-31)

### Added
- Support for the `OUT PC` and `ISR` instructions. Thanks @[aaronjamt](https://github.com/aaronjamt).
- Type-hints for documentation and to improve maintainability.

## v0.78.0 (2023-03-25)

### Added
- Support for the `IN` instruction.
- Support for the `MOV PC` instruction. Thanks @[aaronjamt](https://github.com/aaronjamt).

### Changed
- Improved support for advancing the program counter.

### Removed
- Dropped support for older versions of Python (< 3.10.10)
