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
