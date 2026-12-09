# Acer Nitro 5 AN515-56 - Hackintosh EFI

OpenCore EFI for the Acer Nitro AN515-56.

## Hardware

| Component | Specification |
| --------- | ------------- |
| CPU | Intel Core i7-11370H |
| iGPU | Intel Iris Xe Graphics |
| dGPU | NVIDIA GeForce GTX 1650 Mobile |
| RAM | 16 GB |
| Display | 15.6" FHD 144hz |

## Configuration

- **Bootloader:** OpenCore
- **BL Version:** 0.8.7
- **MacOS:** Tahoe 26.7

## What's working & not

This table shows what part of the system works or not. If you made a part working please open a [Pull Request](https://github.com/Kleo08s/AN515-56-OC/pulls), thank you!

| Part | Status | Note |
| --------------- | --------------- | --------------- |
| Audio | Working | - |
| Bluetooth | Partially working | - |
| Display | Working | Currently putting the system in rest mode after waking up doesn't turn the display on again, but the system will. |
| Graphics | Working | NVIDIA GPU is disabled since untested. |
| USB | Working | - |
| WiFi | Working | - |

> [!WARNING]
> **AWDL** (Apple Wireless Direct Link) is an experimental feature, meaning that most of the time all the services that depend on it don't work: AirDrop, Apple Watch Unlock, Sidecar, Universal Clipboard, Handoff, AirPlay, Continuity Camera and Multipeer Connectivity.

*Other parts that are not specified on the table are probably working.*

## How to use

1. Download this repo's code, create a folder named "OC" and put all the files here, removing the `.git` and `README.md` files.
2. Format a USB drive with at least 8GB on **Fat32**, create a folder named "EFI" on root and place the "OC" folder inside it.
3. Download [MacOS 26 recovery](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/macrecovery) and place it on a folder named "BOOT" on the "EFI" folder.
4. Boot the PC to USB and start MacOS installation.
5. When installation and done, download [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics) and reboot the PC.

## Disclaimer

This repository contains my personal Hackintosh EFI Configuration.

Hardware compatibility may vary depending on BIOS settings, hardware revisions and MacOS versions.

**Important:** Do not use this EFI as-is without reviewing and adapting the configuration to your own hardware.

## Credits

Thanks to the [OpenCore](https://github.com/acidanthera/OpenCorePkg) and [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) communities for their documentation and resources.
