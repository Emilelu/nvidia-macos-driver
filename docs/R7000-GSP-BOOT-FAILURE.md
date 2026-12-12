# R7000 (GTX 1650 mobile / TU117) — GSP boot fails, display never attaches

Date: 2026-12-12. Evidence from the R7000 under macOS 15.8.3 with 独显直连 (dGPU owns the internal panel).

## Symptom
- `NVRM` pass 1 reaches `PASS 1 REACHED`; MSI 1 armed; `rm_init_adapter()` starts.
- Firmware loads: `gsp_tu10x.bin` (16,692,112 B) and `ucodes_tu10x.bin` (12,532,480 B).
- After ~1.3 s: `rm_init_adapter -> FAILED` (`go(2) -> 0xe00002bc`), no `NVRMDisplay` is published, so
  `NVRMFB` (`IOProviderClass = NVRMDisplay`) never attaches (`NVRMNVDAFramebuffer=0`), both screens stay dark.

## Regdump at failure
```
BOOT_0                          @0x000000 = 0x167000a1   (TU117)
PGSP_FALCON_MAILBOX0/1          @0x110040 = 0x00000000
PGSP_FALCON_HWCFG2              @0x1100f4 = 0x000007f7
PGSP_FALCON_OS                  @0x110080 = 0x00000000
PGSP_FALCON_IRQSTAT             @0x110008 = 0x00000000
GSP_RISCV_CPUCTL                @0x111388 = 0x00000000   (bit7 active=0, bit4 halted=0)
GSP_RISCV_BCR_CTRL              @0x111668 = 0x00000000
PGSP_MAILBOX(0/1)               @0x110804/8 = 0
PFB_PRI_MMU_WPR2_ADDR_LO        @0x1fa824 = 0x1ffffe00
PFB_PRI_MMU_WPR2_ADDR_HI        @0x1fa828 = 0x00000000
GFW_BOOT_PROGRESS               @0x118234 = 0x000003ff
```
The GSP RISC-V core never goes active and no mailbox message arrives.

## Notes for the real fix
- The dGPU registers are valid in 独显直连 (boot raster head 0 measures 60.000 Hz), so this is not a D3cold
  problem: it is the GSP boot itself.
- `PG00._ON` / `SGPC(1)` evaluate to `0xe00002c2` (kIOReturnBadArgument) from the driver's ACPI device;
  the real power-on sequence runs in firmware before macOS in this mode, so this is expected here.
- Next things to check in RM's GSP boot: WPR2 placement (0x1ffffe00 looks low for a 4 GB part), whether
  the display engine must be stopped before `kgspBootGspRm`, and whether MSI is actually delivered to
  the GSP (IRQSTAT stays 0).

## Root cause (2026-12-12 16:20)

Turing (TU10x/TU11x) GSP boot is not a plain Falcon boot: RM must run
**VBIOS FWSEC-FRTS (WPR2 carve) -> SEC2 Booter Load (fuse-patched) -> RISC-V bootloader -> gsp_tu10x.bin -> split-RM**.
If the SEC2 Booter Load never runs (or the booter ucode is not found), the GSP core stays in reset:
Falcon CPUCTL HALTED, RISC-V CPUCTL 0, MAILBOX0/1 do not retain the LibOS args — exactly the regdump above.

External confirmation on the same machine class (TU117, Lenovo subsystem 3a43):
https://github.com/nvdriver/nvdriver/issues/74 — "TU117 (GTX 1650 Ti Mobile): GSP-RM never starts — Turing boot path has no SEC2 Booter Load".
The fix there was to add `nvidia/tu116/gsp/booter_load-580.bin` / `booter_unload-580.bin` and run the SEC2 Booter Load.

Our RM build does contain the booter bindata (`___kgspGetBinArchiveBooterLoadUcode_TU116` and friends in libnvkernel.a),
so the next step is instrumentation of `kgspBootstrap_TU102` (kernel_gsp_tu102.c):
- log `kgspGetFrtsSize_HAL()` and the `kvbiosExecuteFwsecFrtsCmd_HAL()` status (VBIOS access on this Hackintosh may fail);
- log `kflcnResetIntoRiscv_HAL()` and `kgspProgramLibosBootArgsAddr_HAL()` results;
- log `kgspExecuteBooterLoad_HAL()` status and the SEC2 mailbox0/1 values.

That will tell whether the failure is VBIOS FWSEC, the booter ucode lookup, or the SEC2 boot itself.

## Instrumentation to apply on the R7000 build (OGKM 620.70.06)

File: `src/nvidia/src/kernel/gpu/gsp/arch/turing/kernel_gsp_tu102.c`, in `kgspBootstrap_TU102`:

```c
// before the FRTS block
NV_PRINTF(LEVEL_ERROR, "R7000-GSP: frts size 0x%x\n", (unsigned)kgspGetFrtsSize_HAL(pGpu, pKernelGsp));
// inside the if, after kflcnReset_HAL and after kvbiosExecuteFwsecFrtsCmd_HAL
NV_PRINTF(LEVEL_ERROR, "R7000-GSP: falcon reset 0x%x\n", rst);
NV_PRINTF(LEVEL_ERROR, "R7000-GSP: FWSEC-FRTS 0x%x\n", fw);
// around kgspExecuteBooterLoad_HAL
NV_PRINTF(LEVEL_ERROR, "R7000-GSP: booter load begin (mode %u, args 0x%llx, ucode %p)\n", ...);
NV_PRINTF(LEVEL_ERROR, "R7000-GSP: booter load status 0x%x\n", status);
```

Rebuild with `build/build_rm620.sh` on the R7000 (isolated `~/nvbuild-work`), then `build_nvrm.sh`
against the new `libnvkernel.a`. Boot 15 (独显直连) and read `log show --last boot | grep R7000-GSP`.
