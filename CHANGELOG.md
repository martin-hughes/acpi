# Changelog

This changelog covers significant changes in each version *after* v6.1.1.

## Upcoming

* Better support for CopyObject ([PR](https://github.com/rust-osdev/acpi/pull/382))
* Update all dependencies (except for `acpi-dumper`) to their latest version as of 16th
  December 2026.

## v7.0.0-pre2

* Support for new ACPI tables: `DMAR`, `SRAT`, and `SLIT`.
* Bug fixes for the `Divide`, `If`, `ToString`, `DerefOf`, `Increment`, and `Decrement` operations.
* Reworking of the `FADT` to split single large register blocks into logical registers.
    * Removal of `MappedGas::read_u16` and `MappedGas::write_u16` as they are no longer needed.
    * `pm1a_event_block()` and `pm1b_event_block()` return those logical registers instead of the
      single large block.
    * `set_enable_flags`, `pending_events` and `clear_events` are now fallible (instead of
      panicking) and return a Result.

## v7.0.0-pre1

> This document was started a bit late, so some breaking changes may be missing. Please open PRs if
> so.

### Breaking changes since v6.1.1

* Tools names change from snake_case to kebab-case (to match recent convention)
* Send / Sync correctness is improved. (not likely to impact users of this crate, but possible)
  ([PR](https://github.com/rust-osdev/acpi/pull/361))
* `PhysicalMapping` is reworked:
    * Handlers now create and free `RawPhysicalMapping` objects (an API change to the Handlers), and
      `PhysicalMapping` stores those.
    * All fields on `PhysicalMapping` are replaced by methods.
* `NativeMethod` is constrained to Send + Sync (see
  the [PR](https://github.com/rust-osdev/acpi/pull/367))
* `AcpiQuirks` is introduced.
  ([commit](https://github.com/rust-osdev/acpi/commit/a4fbf7f8193f604d1086fa5c1d4269fd7c706a04))
    * `AcpiTables::from_rsdt` changes signature.
* Interpreter's `install_region_handler` now takes `Box<R>` where `R` is a region handler and
  appropriate constraints ([PR](https://github.com/rust-osdev/acpi/pull/318)) - region handlers need
  not be of the same concrete type.
* Some functions take `IntegerSize` instead of raw byte sizes.
* `IrqDescriptor` now supports multiple IRQs.
* Some parameters are changed to be references.
* `MappedGas::map_gas` changes from taking a reference to a value.

### Other new features

* Support for:
    * `Match`.
    * `CopyObject`
    * Bank and Index fields.
* Infinite while loops and infinite recursion are stopped.
* Unit tests can now include ASL snippets.

### Selected bug fixes

* Namespace lookups apply correct search rules.
* Mutexes and the Global lock work.
* PCI addresses are resolved correctly.
* Various fixes for `Store`.
* `Continue` works when called inside `If` statements.
