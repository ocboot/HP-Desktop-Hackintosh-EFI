# HP Desktop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-1-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP Desktop** (Desktop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP t640 Thin Client** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-Desktop-Hackintosh-EFI/releases/download/latest/HP-t640-Thin-Client-EFI.7z) · [Details](https://ocboot.com/hp-t640-thin-client-efi/) |

## Model Notes & BIOS Settings

### HP t640 Thin Client

First time seeing a dual-core AMD Ryzen CPU, and fortunately macOS installs and runs reasonably well on it. macOS Ventura 13 is recommended.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-Desktop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
