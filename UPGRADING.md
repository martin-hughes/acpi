# Upgrading versions

The following is guidance for changes you will need to make when upgrading to newer versions of the
crate.

> Not all steps will be relevant if moving to or between `pre` or `rc` releases

## v6.1.1 to v7.0.0 (upcoming)

### AML interpreter is now optionally Send + Sync

`Interpreter` previously claimed to be Send + Sync, when it was not. In v7.0.0 it *is* Send + Sync,
and you now have the option of using a non-Send, non-Sync version.

* `Interpreter<H>` is now a type alias for `BaseInterpreter<H, dyn RegionHandler + Send + Sync>`
  instead of a standalone struct. Another alias, `NoSendInterpreter<H>` may be useful if you do not
  need threading support.
* Most code that names `Interpreter<H>` should keep working, but you may need to fall back on
  `BaseInterpreter`
* Wrap all region handlers in `Box` when passing to `install_region_handler`
    * These must be Send + Sync if using `Interpreter`, but it is optional otherwise.
* Ensure any `NativeMethod`s are Send + Sync (we aim to relax this in future)
* Check for any calls to `Object::to_integer` or `Object::to_buffer`. Construct an `IntegerSize` as
  needed to pass to these functions.
* There are other, minor, type changes that should not pose a significant problem.

### Physical memory mapping and `Handler`

The way physical memory is mapped has been reworked.

* The `Handler` API has changed to use `RawPhysicalMapping` (which is new) instead of
  `PhysicalMapping`.
* To map a region, use `PhysicalMapping::new(address, size, handler)` instead of
  `handler.map_physical_region(..)`.
* Continue to rely on the automatic `drop` behaviour of `PhysicalMapping` to unmap regions.
* All `PhysicalMapping` fields have been replaced by accessor methods.

### `AcpiTables`, the RSDP and `AcpiQuirks`

Some systems do not present a valid RSDP revision. `AcpiQuirks` is introduced to handle this case.

* The default behaviour remains to assume that the RSDP is valid, otherwise use
  `AcpiTables::from_rsdp_with_quirks` or `AcpiTables::from_rsdt_with_quirks`.
* The `rsdp_revision` field of `AcpiTables` has been removed, replaced by `quirks: AcpiQuirks`.
* `AcpiTables::from_rsdt` changes signature from `from_rsdt(handler, rsdp_revision, rsdt_address)`
  to  `from_rsdt(handler, rsdt_address, rsdt_entry_size)`.
* XSDP checksum validation now matches the Linux behaviour, so some RSDPs that were previously
  rejected may be accepted.

### Resource descriptors

Multiple IRQ descriptors are now supported.

* `IrqDescriptor::irq` is replaced with `irqs`, which has type `Irqs`
* `Irqs` is an enum for single- or multiple-IRQ descriptors. Update your code to handle either case.

### Fixed hardware registers

The event register blocks have been separated into individual register, for ease of access.

* `Pm1EventRegisterBlock::pm1a` and `pm1b` are replaced with separate status and enable registers:
  `pm1a_sts`,  `pm1a_en`, `pm1b_sts` and `pm1b_en`.
* Update any code that previously relied on writing to specific locations in `pm1a` or `pm1b` to
  refer to the new registers.
* All functions dealing with the `Pm1EventRegisterBlock` now return a `Result` instead of
  potentially panicking on failure. You should add error handling as needed.