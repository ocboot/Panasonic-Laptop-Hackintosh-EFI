# Panasonic Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Panasonic Laptop** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Panasonic CFLV9 CFSV9** | - | - | macOS | [Download 7z](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases/download/latest/Panasonic-CFLV9-CFSV9-EFI.7z) · [Details](https://ocboot.com/panasonic-cflv9-cfsv9-efi/) |
| **Panasonic CFSV7 CFLV7** | - | - | macOS | [Download 7z](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases/download/latest/Panasonic-CFSV7-CFLV7-EFI.7z) · [Details](https://ocboot.com/panasonic-cfsv7-cflv7-efi/) |
| **Panasonic CFSV8 CFLV8** | - | - | macOS | [Download 7z](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases/download/latest/Panasonic-CFSV8-CFLV8-EFI.7z) · [Details](https://ocboot.com/panasonic-cfsv8-cflv8-efi/) |
| **Panasonic CFSX4 CFNX4** | - | - | macOS | [Download 7z](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases/download/latest/Panasonic-CFSX4-CFNX4-EFI.7z) · [Details](https://ocboot.com/panasonic-cfsx4-cfnx4-efi/) |
| **Panasonic CFSZ6** | - | - | macOS | [Download 7z](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases/download/latest/Panasonic-CFSZ6-EFI.7z) · [Details](https://ocboot.com/panasonic-cfsz6-efi/) |

## Model Notes & BIOS Settings

### Panasonic CFLV9 CFSV9

Panasonic CFLV9-1H (10th Gen Comet Lake-U, i5-10300U) Hackintosh, verified on Sonoma 14.7.5.

Both trackpad and touchscreen work, though the Trackpad preference pane is missing. Notes: rebooting from Windows into macOS causes audio to stop working—shut down and cold-boot directly into macOS.

Marketing models: Panasonic Let's note CF-LV9 / CF-SV9

Compatible models: Compatible across the Panasonic Let's note CF-LV9 series (e.g., i5-10310U / i7-10810U and other 10th Gen Comet Lake variants, including CFLV9-1 / CFLV9-1H / CFLV90 batches) as well as the 12.1-inch sibling CF-SV9 series.

If there is no sound after rebooting from Windows into macOS, shut down and power on directly into macOS.

### Panasonic CFSV7 CFLV7

Marketing models: Panasonic Let's note CF-SV7 / CF-LV7

Compatible models: Compatible across the Panasonic Let's note CF-SV7 series (e.g., i5-8350U / i5-8250U / i7-8550U / i7-8650U and other 8th Gen Kaby Lake-R quad-core variants), as well as the 14-inch sibling CF-LV7 series.

### Panasonic CFSV8 CFLV8

Panasonic CFSV8-2 (8th Gen Whiskey Lake-U, i5-8365U) Hackintosh, verified on Sonoma 14.7.7.

The Panasonic Let's note line is a classic Japanese business laptop: 12.1-inch 3:2 display, just over 1kg, dual-battery design, and great battery life for mobile work. The i5-8365U is an 8th Gen low-power U-series chip with mature UHD 620 support; this build is based on macOS Ventura 13.6.

Marketing models: Panasonic Let's note CF-SV8 / CF-LV8

Compatible models: Compatible across the Panasonic Let's note CF-SV8 series (e.g., i5-8365U / i5-8265U / i7-8565U / i7-8665U and other 8th Gen Whiskey Lake quad-core variants), as well as the 14-inch sibling CF-LV8 series.

### Panasonic CFSX4 CFNX4

Panasonic CFSX4-1 (5th Gen Broadwell, i5-5300U, HD 5500 iGPU) Hackintosh, verified on Big Sur 11.6.8.

An older 5th Gen HD 5500 iGPU-only laptop running Big Sur with full driver support—makes a solid legacy daily driver.

Marketing models: Panasonic Let's note CF-SX4 / CF-NX4

Compatible models: Compatible across the Panasonic Let's note CF-SX4 series (e.g., i5-5300U / i5-5200U / i7-5500U / i7-5600U and other 5th Gen Broadwell variants) as well as the ODD-less sibling CF-NX4 series.

### Panasonic CFSZ6

Marketing models: Panasonic Let's note CF-SZ6

Compatible models: Compatible across the Panasonic Let's note CF-SZ6 series (e.g., i7-7600U / i5-7300U / i5-7200U and other 7th Gen Kaby Lake variants); theoretically also interchangeable with the same-gen 14-inch CF-LX6 series.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Panasonic-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
