# OpenCore EFI for ASRock B450M Pro4 (AMD Hackintosh)

![System Image](https://github.com/Dr-Dreams/ASROCK-B450M-PRO4-HACKINTOSH/blob/main/System_Image.png)

**OpenCore:** 1.0.8  
**Tested macOS:** Sequoia 15.8.1 (24H32)  
**SMBIOS:** MacPro7,1

## Contents

- [Hardware](#hardware)
- [What works](#what-works)
- [What's in the EFI](#whats-in-the-efi)
- [Build your own EFI](#build-your-own-efi-alternative)
- [Installation](#installation)
- [Post-install](#post-install)
- [Optional tweaks](#optional-tweaks)
- [Updating](#updating)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)

## Hardware

| Component | Model |
|---|---|
| CPU | AMD Ryzen 5 3500 (6 cores) |
| Motherboard | ASRock B450M Pro4 |
| RAM | 16 GB (2 x 8 GB) XPG Gammix D30 3200 MHz |
| GPU | Gigabyte RX 5500 XT OC 8 GB |
| Onboard audio | Realtek ALC892 |
| USB audio | Aropana USB 2-in-1 adapter |
| Ethernet | Realtek RTL8111 |
| Wi-Fi | TP-Link Archer T2U (AC600, USB) |
| Storage | WD Blue SN550 500 GB NVMe |

## What works

| Feature | Status |
|---|---|
| Apple TV (DRM) | Working |
| HDMI audio | Working, with Shaneee's PAT patch |
| USB audio adapter | Recommended for sound and microphone |
| 3.5 mm microphone | May not work properly on AMD |
| Wi-Fi (USB) | Not covered by this EFI. It needs a separate third-party driver |
| AirDrop and Handoff | Not available with this Wi-Fi adapter |

## What's in the EFI

**ACPI**

- `SSDT-EC-USBX-AMD.aml`: embedded controller and USB power
- `SSDT-PLUG.aml`: CPU power management
- `SSDT-USB-Reset.aml`: resets the USB hubs for mapping

**Drivers:** `HfsPlus`, `OpenRuntime`, `OpenCanopy`, `ResetNvramEntry`

**Kexts**

| Kext | Purpose |
|---|---|
| Lilu | Base for other patching kexts |
| VirtualSMC | SMC emulation |
| WhateverGreen | Graphics and DRM fixes |
| AppleALC | Onboard audio |
| RealtekRTL8111 | Ethernet |
| NVMeFix | NVMe power management |
| RestrictEvents | CPU name and update fixes |
| AppleMCEReporterDisabler | Prevents an AMD kernel panic |
| AMDRyzenCPUPowerManagement | Ryzen power management |
| SMCAMDProcessor | CPU sensors |
| SMCRadeonSensors | GPU sensors |
| USBMap | USB port map for this board |

**Boot arguments**

| Argument | Purpose |
|---|---|
| `agdpmod=pikera` | Fixes the black screen on Navi GPUs |
| `unfairgva=1` | DRM setting |
| `npci=0x3000` | PCI workaround. See [Optional tweaks](#optional-tweaks) |

## Build your own EFI (alternative)

You can also build an EFI with these community tools, then tweak it to suit your PC. This helps most if your hardware differs from mine.

### [OpCore Simplify](https://github.com/lzhoang2801/OpCore-Simplify)

Creates an OpenCore EFI automatically from your hardware details, including kexts and ACPI patches. Treat the result as a starting point:

- Check GPU and macOS compatibility in the tool before building.
- It disables System Integrity Protection (SIP) as part of its configuration. Check that setting if you want SIP on.
- Check the SMBIOS model, CPU core patches, audio layout and boot arguments.
- Map your own USB ports.

### [OCAuxiliaryTools (OCAT)](https://github.com/ic005k/OCAuxiliaryTools)

A graphical editor for `config.plist`. It can also help you back up your EFI and update OpenCore and kexts.

- Back up your EFI before updating anything.
- After saving, check the config with `ocvalidate` from the same OpenCore release as your EFI.

Neither tool guarantees a working system on the first try. Test from a USB stick, and read the [Dortania guide](https://dortania.github.io/OpenCore-Install-Guide/) to understand what was changed.

## Installation

> Back up your data first. Test from a USB stick before touching your internal drive.

### Step 1: BIOS settings

| Option | Setting |
|---|---|
| SATA Mode | AHCI |
| Above 4G Decoding | Enabled |
| XHCI Hand-off | Enabled |
| SVM | Enabled |
| XMP profile | Enabled |
| CSM | Disabled |
| Resizable BAR | Disabled |
| Secure Boot | Disabled |
| Serial and Parallel ports | Disabled |

Names can differ between BIOS versions. Skip any option you don't have.

### Step 2: Create the USB installer

Follow the [Dortania installer guide](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) and choose macOS Sequoia.

### Step 3: Copy the EFI

Download this repository. Copy `BOOT` and `OC` into the `EFI` folder on the USB stick's EFI partition:

```
EFI
├── BOOT
└── OC
```

### Step 4: Add your own SMBIOS

Never reuse serial numbers from a public EFI.

1. Download [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Generate values for `MacPro7,1`.
3. Open `OC/config.plist` with [ProperTree](https://github.com/corpnewt/ProperTree).
4. Go to `PlatformInfo` → `Generic` and fill in:

| Key | Value |
|---|---|
| `SystemSerialNumber` | Serial |
| `MLB` | Board Serial |
| `SystemUUID` | SmUUID |
| `ROM` | Your Ethernet MAC address, without colons |

Keep `MacPro7,1`. The included `USBMap.kext` is tied to this model.

### Step 5: Check the CPU core count

**Ryzen 5 3500 users can skip this step.** It is already set to 6 cores.

For another CPU, go to `Kernel` → `Patch` and edit the four `Force cpuid_cores_per_package` entries. Change only the second byte of `Replace` (shown here as `06`):

| Patch for | Replace value |
|---|---|
| 10.13-10.14 | `B8 06 00 00 00 00` |
| 10.15-11.0 | `BA 06 00 00 00 00` |
| 12.0-13.2 | `BA 06 00 00 00 90` |
| 13.3+ | `BA 06 00 00 00` |

| Physical cores | 4 | 6 | 8 | 12 | 16 |
|---|---|---|---|---|---|
| Hex | `04` | `06` | `08` | `0C` | `10` |

A different motherboard also needs its own USB map and may need different ACPI files and settings.

### Step 6: Install macOS

1. Boot from the USB stick.
2. In the OpenCore picker, choose the macOS installer.
3. In Disk Utility, erase the target drive as **APFS** with a **GUID** partition map. This deletes everything on it.
4. Install macOS. The PC restarts several times. Pick the macOS installer entry each time until your new volume appears.

## Post-install

### Boot without the USB stick

Mount the EFI partition of your internal drive (for example with [MountEFI](https://github.com/corpnewt/MountEFI)) and copy `BOOT` and `OC` into its `EFI` folder. If you dual-boot, don't delete the other folders there.

### Protect the boot entry (optional)

Only on the internal drive, set `Misc` → `Boot` → `LauncherOption` to `Full`.

### Fix apps that crash on AMD (optional)

Some apps that use Intel's math library, including some Adobe apps, fail on AMD. These third-party scripts can help. Read them before running them:

- [Ryzen patch](https://github.com/mikigal/ryzen-hackintosh/blob/master/Resources/ryzen_patch.sh)
- [Adobe patch](https://github.com/mikigal/ryzen-hackintosh/blob/master/Resources/adobe_patch.sh)

## Optional tweaks

Change one thing at a time and keep a working USB stick.

### Remove `npci`

With Above 4G Decoding enabled, you can try removing `npci=0x3000` from:

`NVRAM` → `Add` → `7C436110-AB2A-4BBB-A880-FE41995C9F82` → `boot-args`

### Onboard audio is silent

The EFI uses layout 4. Add `alcid=1`, `alcid=7` or `alcid=11` to `boot-args` and test one at a time.

On macOS Tahoe, AppleHDA was removed, so use USB audio.

### HDMI/DisplayPort audio is broken

Shaneee's PAT patch is enabled by default. **If your audio works, leave it alone.**

| | Shaneee (default) | Algrey |
|---|---|---|
| GPU performance | Better | Worse |
| HDMI/DP audio | May not work | Works |

To switch, find the `mtrr_update_action` entries marked `15.0+` under `Kernel` → `Patch`. Disable Shaneee's and enable Algrey's. Never enable both.

## Updating

- **macOS:** make a backup and a working USB copy of your EFI first. Only 15.8.1 is listed here as tested.
- **OpenCore and kexts:** update them together, then check your config with the `ocvalidate` tool from the **same** OpenCore release.

## Troubleshooting

| Problem | Try this |
|---|---|
| Black screen | Check that `agdpmod=pikera` is in `boot-args` |
| Stuck or panic at boot | Add `-v keepsyms=1 debug=0x100` to `boot-args` and read the last lines |
| Old settings still apply | Choose **Reset NVRAM** in the OpenCore picker |
| Sleep or USB problems | Check the [USB mapping guide](https://dortania.github.io/OpenCore-Post-Install/usb/) |

More help:

- [Dortania AMD Zen guide](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html)
- [AMD-OSX Discord](https://discord.gg/EfCYAJW)
- [AMD-OSX Forum](https://forum.amd-osx.com)

## Credits

- [Apple](https://apple.com) for macOS
- [AMD-OSX](https://github.com/AMD-OSX) for the AMD kernel patches
- [Acidanthera](https://github.com/acidanthera) for OpenCore and most kexts
- [Trulyspinach](https://github.com/trulyspinach) for Ryzen power management and monitoring kexts
- [Mieze](https://github.com/Mieze) for RealtekRTL8111
- [DhinakG](https://github.com/USBToolBox) for USBToolBox
- [XLNC](https://github.com/naveenkrdy) for the Adobe patches and AppleMCEReporterDisabler
- [Pavo](https://github.com/Pavo-IM) for AppleMCEReporterDisabler research
- [tomnic](https://www.macos86.it/profile/69-tomnic/) for libfakeintel.dylib
- [mikigal](https://github.com/mikigal/ryzen-hackintosh) for the patch scripts
- [Dortania](https://github.com/dortania) for the OpenCore guides
- [lzhoang2801](https://github.com/lzhoang2801) for OpCore Simplify
- [ic005k](https://github.com/ic005k) for OCAuxiliaryTools
- [SocketByte](https://github.com/SocketByte) for README maintenance and being a great friend