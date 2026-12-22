# Lenovo LOQ 15AHP10 (Ryzen 7 250 / RTX 5060 Laptop) — macOS Tahoe 26 OpenCore EFI

OpenCore `1.0.9` EFI configuration for **Lenovo LOQ 15AHP10** (`83JG` / `LENOVO LNVNB161216`, BIOS `R8CN22WW`) running **macOS Tahoe 26 (`26.7.1`)** with full hardware acceleration, Wi-Fi 6, Bluetooth, AirDrop/Handoff, I2C touchpad, battery indicator, brightness control, and native macOS Low Power Mode.

> [!IMPORTANT]
> **SMBIOS / Serial Numbers are Masked!**
> Before booting, you **MUST** generate your own `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` for **`MacBookPro16,1`** using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (or `macserial`) and update `EFI/OC/config.plist` under `PlatformInfo -> Generic`.
> The placeholders (`C02000000000`, `C0200000000000000`, `00000000-0000-0000-0000-000000000000`, `112233445566`) are intentionally invalid for Apple services.

---

## Hardware Specifications

| Component | Details |
|---|---|
| **Laptop / Board** | Lenovo LOQ 15AHP10 (`83JG` / `LENOVO LNVNB161216`, BIOS `R8CN22WW`) |
| **CPU** | AMD Ryzen 7 250 (8 Cores / 16 Threads, Zen 4 HawkPoint, Family `0x19` Model `0x75`) |
| **dGPU** | NVIDIA GeForce RTX 5060 Laptop GPU (`10DE:2D59`, 8 GB VRAM, native 8 GB BAR1) |
| **iGPU** | AMD Radeon 780M Graphics (`1002:1900`, hidden via `DeviceProperties`) |
| **Storage** | Micron 2500 NVMe SSD (internal, DRAM-less — works without `NVMeFix.kext`) |
| **Ethernet** | Realtek RTL8111 / PCIe GbE (`10EC:8168`) |
| **Wi-Fi / Bluetooth** | Realtek RTL8852BE (`10EC:B852` / USB BT `0BDA:4853`) |
| **Audio** | Realtek ALC257 (`10EC:0257`, subsystem `17AA:3DDD`, on `1022:15E3`) |
| **PS/2 Keyboard** | Standard PS/2 (`FUJ7401` / `KBC0`) |
| **Touchpad** | Goodix I2C HID (`GXTP5100`, `27C6:01E0`, on `AMDI0010:00` + `AMDI0030:00` GPIO pin 3) |

### Required BIOS Settings

- **Graphics Mode**: `Discrete Graphics` (MUX direct to internal `eDP-2` panel)
- **Above 4G Decoding**: Enabled (required for full 8 GB BAR1)
- **Secure Boot**: Disabled
- **CSM**: Disabled

---

## What Works on macOS Tahoe 26

- **NVIDIA RTX 5060 Metal 3 + Full 8 GB BAR1**: Powered by NullMoth `1401` (`v3.4.1`) with `ResizeAppleGpuBars = -1`, `nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth -nvrmnobootscreen`, unused AMD 780M iGPU hidden via `DeviceProperties` (`class-code = FFFFFFFF`, `IOName = #display`), and `AGDP` `board-id -> board-ix` kernel patch for `MacBookPro16,1` (no `WhateverGreen.kext` needed).
- **Wi-Fi 6 + Bluetooth + AirDrop / Handoff (`RTL8852BE`)**: Powered by [`xnpty/RTLAirLink`](https://github.com/xnpty/RTLAirLink) `v1.1.1` (`RTLAirBridge.kext`, `RTLAirLink.kext`, `RTLAirLinkFront.kext`, legacy `IOSkywalkFamily` / `IO80211FamilyLegacy` without `AirPortBrcmNIC`, `AMFIPass.kext`) + `BlueToolFixup.kext` + `RealtekBluetoothFirmware.kext` (`-btlfxallowanyaddr`).
- **USB Mouse Lag Fix (AMD Phoenix xHCI)**: `XhciNudge.kext` (`v1.0.0`) + `xhcinudge=1` fixes dropped single-MSI interrupts on AMD xHCI controllers.
- **Internal Keyboard & Key-Repeat / JIS Fix**: `VoodooPS2Controller` + `VoodooPS2Keyboard` + `SSDT-LOQ-KBD.aml` (`e050` Breakless PS2 fix) + `ps2rst=0` + `prev-lang:kbd = ja-JP:252` (full JIS key mapping via `Karabiner-Elements` on macOS).
- **Internal I2C Touchpad (`GXTP5100`)**: Updated `VoodooI2C` (`2134ba8`, 2026-12-21) + cleaned `VoodooI2CHID` (removed `Touchscreen` / `Stylus` personalities and scoped `Multitouch` to `Transport = I2C`) + `SSDT-XOSI.aml` (`_OSI to XOSI`) using native `AMDI0030` GPIO interrupts (pin 3). Enable **Tap to Click** in *System Settings → Trackpad*.
- **Battery Indicator**: `SMCBatteryManager.kext` (reads `\_SB_.PCI0.LPC0.BAT1`).
- **Brightness Control**: `BrightnessKeys.kext` (`1.0.4`) + NullMoth `nvrmacpibl=1` (backlight routed directly via RTX 5060 `eDP-2`).
- **AMD Zen 4 CPU Power Management, Sensors & Native Low Power Mode**:
  - `AMDRyzenCPUPowerManagement.kext` (`v3.34.0`, `ZEN4_PROFILE` / CPPC + safe `sti; hlt` idle)
  - `SMCAMDProcessor.kext` (`v3.34.0`, VirtualSMC sensor plugin for temps/clocks/wattage)
  - `AMDRyzenLPMEnabler.kext` (`v1.0.0`, exposes `/dev/xcpm` so macOS Low Power Mode switches CPPC EPP to `255` on `MacBookPro16,1`)
- **Direct Fast Boot**: `SetApfsTrimTimeout = 0`, `Debug.Target = 3`, `Timeout = 1`, `GopBurstMode = False` (important on Insyde UEFI + RTX 5060 8 GB BAR1), `ShowPicker = False`, `HideAuxiliary = True`, `ScanPolicy = 0x301` (APFS/HFS only).
- **Realtek RTL8111 Gigabit Ethernet**: `RealtekRTL8111.kext`.
- **Audio**: Internal speaker output worked on this Tahoe 26 setup without `AppleALC` or `VoodooHDA`.

---

## Important Setup Notes

### 1. First-Time Install / OpenCore Picker Access
- This `config.plist` has **`ShowPicker = False`** and **`ScanPolicy = 0x301`** for fast direct boot into macOS Tahoe.
- Hold **`ESC`** immediately after selecting OpenCore from the BIOS (`F12`) menu to reveal the picker, **or** set `Misc -> Boot -> ShowPicker = True` and `Misc -> Security -> ScanPolicy = 0` while installing macOS from USB.
- Keep **`UEFI -> Output -> GopBurstMode = False`** — enabling it causes an instant UEFI shutdown on Insyde UEFI + RTX 5060 8 GB BAR1 right after `OC: Watchdog status is 0`.

### 2. Recommended `pmset` Settings (Post-Install on macOS)
Because the Lenovo LOQ 15AHP10 firmware exposes **`s2idle` only** (no hardware S3 `deep` sleep), disable macOS sleep/hibernation and use display sleep + native Low Power Mode on battery:

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 proximitywake 0 tcpkeepalive 0 ttyskeepawake 0 sleep 0
sudo pmset -b lowpowermode 1 displaysleep 5
sudo pmset -c lowpowermode 0 displaysleep 15
```

### 3. Enabled Kext Overview (29 Enabled)

| Category | Kexts |
|---|---|
| Core / Patches | `Lilu.kext`, `NMTrust.kext`, `VirtualSMC.kext`, `AppleMCEReporterDisabler.kext`, `ForgedInvariant.kext` |
| Graphics / Display | `BrightnessKeys.kext` (+ NullMoth `1401` in `/Library/Extensions`) |
| Wi-Fi / BT / AirDrop | `RTLAirBridge.kext`, `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, `AMFIPass.kext`, `RTLAirLink.kext` (+ `RTLAirLinkFront.kext`), `BlueToolFixup.kext`, `RealtekBluetoothFirmware.kext` |
| Ethernet / USB | `RealtekRTL8111.kext`, `USBToolBox.kext`, `LOQUSBMap.kext`, `XhciNudge.kext` |
| Input / Touchpad | `VoodooPS2Controller.kext` (+ `VoodooPS2Keyboard.kext`), `VoodooI2C.kext` (+ `VoodooI2CServices`, `VoodooGPIO`, `VoodooInput`), `VoodooI2CHID.kext` |
| Battery / Power / LPM | `SMCBatteryManager.kext`, `AMDRyzenCPUPowerManagement.kext`, `SMCAMDProcessor.kext`, `AMDRyzenLPMEnabler.kext` |

---

## Credits & Upstream Licenses

- [**xnpty/RTLAirLink**](https://github.com/xnpty/RTLAirLink) — Native Realtek `rtw89` Wi-Fi 6, AWDL, AirDrop & BT 5.0 Continuity suite (`RTLAirLink.kext` / `RTLAirLinkFront.kext`: **`GPL-2.0-only`**, `RTLAirBridge.kext`: **`AGPL-3.0-only`**). Full corresponding source code and license texts are available upstream at <https://github.com/xnpty/RTLAirLink>.
- [**NullMoth / 1401 (`nvidia-macos-driver`)**](https://github.com/nullmoth/1401) — NVIDIA Blackwell RTX 5060 Metal 3 acceleration stack for macOS.
- [**MonkaKokosowa/XhciNudge**](https://github.com/MonkaKokosowa/XhciNudge) — AMD Phoenix xHCI single-MSI interrupt fix.
- [**VoodooI2C**](https://github.com/VoodooI2C/VoodooI2C) (`dortania/build-repo` `2134ba8`) — I2C HID touchpad driver stack.
- [**DrogaBox/SMCAMDProcessor-personal**](https://github.com/DrogaBox/SMCAMDProcessor-personal) — `AMDRyzenCPUPowerManagement` & `SMCAMDProcessor` v3.34.0 (Tahoe Edition).
- [**brkbrlz16/AMDRyzenLPMEnabler**](https://github.com/brkbrlz16/AMDRyzenLPMEnabler) — `/dev/xcpm` Low Power Mode bridge to AMD CPPC EPP.
- [**Acidanthera**](https://github.com/acidanthera) — `OpenCorePkg`, `Lilu`, `VirtualSMC`, `BrcmPatchRAM` (`BlueToolFixup`), `BrightnessKeys`, `VoodooPS2`.
- [**AMD-OSX/AMD_Vanilla**](https://github.com/AMD-OSX/AMD_Vanilla), [**CorpNewt**](https://github.com/corpnewt) (`SSDTTime`, `GenSMBIOS`), and [**USBToolBox**](https://github.com/USBToolBox/tool).
