# Lenovo LOQ 15AHP10 (Ryzen 7 250 / RTX 5060 Laptop) Hackintosh EFI

OpenCore `1.0.9` EFI configuration for **Lenovo LOQ 15AHP10** (`LENOVO LNVNB161216`) that reached the macOS desktop (`macOS Sequoia 15.8.3` / `24.6.0`), shared in response to [r/hackintosh (`Reached desktop on Ryzen 7 250 +5060 Laptop`)](https://www.reddit.com/r/hackintosh/comments/1y13mm3/comment/19t6n19dyhiyq/).

> [!IMPORTANT]
> **SMBIOS / Serial Numbers are Masked!**
> Before booting, you **MUST** generate your own `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` for **`MacPro7,1`** using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) and update `EFI/OC/config.plist` under `PlatformInfo -> Generic`.
> The placeholders (`F5K000000000`, `F5K00000000000000`, `00000000-0000-0000-0000-000000000000`, `112233445566`) are intentionally invalid for Apple services.

---

## Hardware Specifications

| Component | Details |
|---|---|
| **Laptop / Board** | Lenovo LOQ 15AHP10 (`LENOVO LNVNB161216`, BIOS `R8CN22WW`) |
| **CPU** | AMD Ryzen 7 250 (8 Cores / 16 Threads, Phoenix `0xA70F52`) |
| **iGPU** | AMD Radeon 780M Graphics (`1002:1900`, unaccelerated in macOS) |
| **dGPU** | NVIDIA GeForce RTX 5060 Laptop GPU (`10DE:2D59`, blocked in this EFI for bring-up) |
| **RAM** | 16 GB |
| **Storage (Tested)** | External USB SSD (`Realtek RTL9210B-CG` `0BDA:9210`, BOT forced via `RTL9210BootTransport.kext`) |
| **Ethernet** | Realtek RTL8111 / PCIe GbE (`10EC:8168`) |
| **Wi-Fi / Bluetooth** | Realtek RTL8852BE (`10EC:B852` / `0BDA:4853`) — unsupported on macOS |
| **PS/2 Keyboard** | Standard PS/2 (`FUJ7401` / `KBC0`) |
| **Touchpad** | I2C HID (`GXTP5100`) |

---

## What Works / Status

- **Working / Tested:**
  - Boots macOS **Sequoia 15.8.3 (`24.6.0`)** to desktop (originally pre-installed in a VM, transferred to an external SSD, and reconciled via Recovery restore/reinstall over the existing OS data).
  - Realtek RTL8111 Gigabit Ethernet.
  - Internal keyboard (`VoodooPS2Controller` + `VoodooPS2Keyboard` + `SSDT-LOQ-KBD.aml`).
  - USB port mapping for all 4 AMD XHCI controllers (`USBToolBox.kext` + `LOQUSBMap.kext`) + external SSD BOT transport (`RTL9210BootTransport.kext`).
- **Not Working / Disabled in This EFI:**
  - **NVIDIA RTX 5060 / GPU Acceleration**: `com.nullmoth.*` drivers are blocked in `Kernel -> Block` and `nvfb=0 nvaccel=0` is set in `boot-args` for safe desktop boot with basic GOP framebuffer output.
  - **Wi-Fi / Bluetooth (`RTL8852BE`)**: Unsupported on macOS (hardware card swap recommended).
  - **Audio / Battery / I2C Trackpad / Brightness**: Kexts exist in `EFI/OC/Kexts/` (disabled by default in `config.plist`) and still require per-machine tuning/testing.

---

## Key OpenCore Highlights for This Motherboard

- **Booter Quirks & MMIO**:
  - `SetupVirtualMap = False`, `FixupAppleEfiImages = True`, `DevirtualiseMmio = True`, `DisableVariableWrite = True`
  - `MmioWhitelist`: `0xE0000000` (PCIe ECAM MCFG), `0xA0300000`, `0xFEC00000`, `0xFEC10000`, `0xFEC20000`, `0xFED80000`, `0xFEE00000`, `0xFF000000`
- **ACPI**:
  - `SSDT-EC.aml`, `SSDT-PLUG-ALT.aml`, `SSDT-USBX.aml`, `SSDT-ALIBFix.aml` (+ `ALIB to XLIB in CB-01`)
  - `SSDT-HPET.aml` + `HPET _STA/_CRS`, `PIC IRQ 2`, `RTC IRQ 8`, `TMR IRQ 0` patches
  - `SSDT-LOQ-KBD.aml` (`RMCF` `e050` Breakless PS2 fix)
- **Kernel**:
  - `DisableRtcChecksum = True`, `LapicKernelPanic = True`, `PowerTimeoutKernelPanic = True`, `ProvideCurrentCpuInfo = True`, `CustomSMBIOSGuid = True`
  - `Lilu.kext`, `VirtualSMC.kext`, `AMFIPass.kext`, `AppleMCEReporterDisabler.kext`, `RealtekRTL8111.kext`, `USBToolBox.kext`, `LOQUSBMap.kext`, `VoodooPS2Controller.kext`, `RTL9210BootTransport.kext`

---

## Credits

- [Acidanthera / OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [AMD OS X / AMD Vanilla Patches](https://github.com/AMD-OSX/AMD_Vanilla)
- [CorpNewt / SSDTTime & GenSMBIOS](https://github.com/corpnewt)
- [USBToolBox](https://github.com/USBToolBox/tool)
