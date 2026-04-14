# EDK II Port for LS1046A Mono Gateway

UEFI firmware port based on [TianoCore EDK II](https://github.com/tianocore/edk2) for the NXP LS1046A-based Mono Gateway platform. Forward-ports the abandoned NXP edk2-platforms tree to current EDK II, replacing hardcoded ACPI tables with DynamicTablesPkg, adding runtime-safe RTC, CAAM entropy, FMan networking, and fixing the LS1046A GICv2 ACPI quirk.

## Status

**Working:** Boots stock Fedora 44 Beta from USB via GRUB → full UEFI boot path (XHCI, GOP/serial ConOut, FAT ESP, EFI variables, ACPI handoff).

**In progress:** FMan ACPI-path Linux binding, RTC runtime services, UART clock auto-detection.

## Patches

Two repos, two patches:

| File | Target | Base commit | Description |
|------|--------|-------------|-------------|
| `edk2.patch` | [edk2](https://github.com/tianocore/edk2) | `b7cf7e465c` | AARCH64 OBJCOPY toolchain entries + Trim.py dep-file newline fix (2 files, 12 insertions) |
| `edk2-platforms.patch` | [edk2-platforms](https://github.com/tianocore/edk2-platforms) | `bc4e91ce03` | MonoGatewayPkg: ACPI, FMan, RTC, CAAM, USB, PlatformDxe (65 files, ~16k lines) |

## Quick start

```bash
# Clone repos at the tested commits
git clone https://github.com/tianocore/edk2.git
cd edk2 && git checkout b7cf7e465c && git submodule update --init && cd ..

git clone https://github.com/tianocore/edk2-platforms.git
cd edk2-platforms && git checkout bc4e91ce03 && cd ..

# Apply patches (--ignore-whitespace handles EDK II's CRLF files)
cd edk2 && git am --ignore-whitespace ../edk2-ls1046a/edk2.patch && cd ..
cd edk2-platforms && git am --ignore-whitespace ../edk2-ls1046a/edk2-platforms.patch && cd ..

# Build (requires aarch64 cross-toolchain)
export GCC_AARCH64_PREFIX=aarch64-linux-gnu-
export PACKAGES_PATH=$(pwd)/edk2:$(pwd)/edk2-platforms
source edk2/edksetup.sh
build -a AARCH64 -t GCC -p Platform/Mono/MonoGatewayPkg/MonoGatewayPkg.dsc
```

## Architecture

- **ACPI via DynamicTablesPkg** — ConfigurationManager publishes `EDKII_CONFIGURATION_MANAGER_PROTOCOL`; generators emit FADT/GTDT/MADT/MCFG/DBG2/SPCR/PPTT on demand
- **GICv2 ACPI fix** — `GICC_ACPI_BASE = 0x0142f000` alias for EOImode=1 SGI delivery (matches DT auto-detection path)
- **Runtime-safe RTC** — Direct I2C MMIO to PCF2131, runtime memory attributes, virtual-address-change callback
- **CAAM entropy** — `ArmTrngLib` backed by NXP CAAM hardware RNG, gated via `MONO_CAAM_ENABLE` DSC flag; RngDxe CAAM depex is a platform-side DSC module override (not a core SecurityPkg edit)
- **FMan DXE** — Publishes `EFI_SIMPLE_NETWORK_PROTOCOL` for DPAA1 Ethernet
- **ACPI table mask** — UEFI variable to toggle individual ACPI tables without rebuilding

## Cleanup applied

These fixes from the original POC patches are already incorporated:

- Removed `devicetree.dts` from repo root (LLM workflow leftover)
- Stripped `/home/moshe/...` host path from `Dsdt.hex` iasl comment
- Replaced 112 `beta_fsl` → `fsl` compat strings in `Fman.asl` (see caveat below)
- Fixed `firmware-name` reference from ls1043 to ls1046 ucode blob
- Dropped whitespace churn, `IncludesAutoGen.py` symptom handlers, `build.py` `_sanitize_depfiles_in_dir()` perf regression from edk2 core patch
- Moved RngDxe CAAM dependency from core SecurityPkg into platform-side DSC override

## Known issues

**RTC runtime path** — Architecture is correct (direct I2C MMIO, runtime memory attributes, virtual-address-change callback, safe degradation) but runtime `GetTime()` is not returning time. Debug by instrumenting the first `MmioRead32` in `GetTime()` to determine if it page-faults (attribute problem) or returns garbage (clock/init problem).

**FMan compat strings** — Original used `beta_fsl,fman`; changed to `fsl,fman` to match Linux's `fsl_fman` driver bindings. If this breaks FMan binding (i.e., `beta_fsl` was deliberate namespace collision avoidance for dual DT/ACPI boot), revert the change and add matching kernel compat strings.

**UART clock** — Input clock hardcoded to 300MHz rather than read from LS1046A clock tree. Works but fragile if RCW changes platform clock configuration.

**USB ExitBootServices** — Reset was added then immediately reverted in the original series. The underlying stale-controller-state issue at OS handoff may still exist.

**MonoSelfTest.c** — 1765 lines, help text missing, needs audit before shipping.

**Dsdt.hex / Fman.hex** — Checked-in iasl artifacts; should be regenerated from `.asl` sources during build.

## License

[BSD-2-Clause-Patent](LICENSE), consistent with [TianoCore EDK II](https://github.com/tianocore/edk2/blob/master/License.txt).