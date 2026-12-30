# Lenovo ThinkPad T480s (Touchscreen) - OpenCore Config
(Almost) Fully working OpenCore configuration to run macOS on the Lenovo ThinkPad T480s (Touchscreen Edition), generated and customized using [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify).

<p align="center">
  <br/>
  <strong>Status: Maintained</strong>
  <br />
  <strong>Version: </strong>1.0
  <br />
  <a href="https://github.com/afh21-21/Thinkpad-T480s-Hackintosh-With-Touch/releases"><strong>Download now »</strong></a>
  <br />
  <a href="https://github.com/afh21-21/Thinkpad-T480s-Hackintosh-With-Touch/issues">Report a Bug</a>
</p>
<br/>

# 📝 Basic Information
* **Build Tool:** Generated with [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify)
* **Variant:** Lenovo ThinkPad T480s — Touchscreen Edition (I2C)
* **Tested OS:** macOS 26 Tahoe
* **SMBIOS:** `MacBookPro15,2`
* **Note on Power & Sleep:** The `OC/ACPI` directory is currently clean/empty, so **Sleep** does not work out of the box yet. Adding custom SSDTs (`SSDT-PLUG`, `SSDT-EC-USBX`) and a dedicated USB map is recommended for proper sleep support.

# ⚙️ Configuration
* The EFI is almost ready to go; you will just need to generate a unique SMBIOS (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) for `MacBookPro15,2` using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before booting.
* Ensure only **one** instance of `VoodooInput.kext` is enabled (`Enabled = True`) in `config.plist` (either inside `VoodooI2C` or `VoodooPS2Controller`, not both).

# ⭐️ Warning
* Always back up your working EFI before making any changes or updating macOS.
* Feel free to open an issue or submit a pull request to help improve sleep and ACPI support!

# 💻 My Hardware

These are the hardware components of my ThinkPad T480s. This OpenCore configuration **should** still work on similar T480s configurations, especially touchscreen models.

| Category | Component |
| :--- | :--- |
| **Model** | Lenovo ThinkPad T480s (Touchscreen Edition) |
| **CPU** | Intel® Core™ i5-8350U (4C/8T, 1.70 GHz – 3.60 GHz, vPro) |
| **GPU** | Intel® UHD Graphics 620 |
| **Memory** | 16 GB DDR4 2400 MHz (8 GB On-board + 8 GB SODIMM) |
| **Storage** | 256 GB M.2 NVMe PCIe Gen3 x4 SSD |
| **Display** | 14.0" FHD (1920x1080) IPS Touchscreen (I2C, Glass Panel) |
| **Ethernet** | Intel® Ethernet Connection I219-V (Gigabit LAN) |
| **Wi-Fi & BT** | Intel® Dual Band Wireless-AC 8265 (Wi-Fi 802.11ac + BT 4.2/5.0) |
| **WWAN** | Fibocom L850-GL 4G LTE-A Cat9 (M.2) |
| **Card Reader** | Realtek Full-Size SD Card Reader |
| **Input** | Backlit Keyboard, TrackPoint, Precision Touchpad & I2C Touchscreen |
| **Ports** | 1x Thunderbolt™ 3, 1x USB-C 3.1 Gen 1, 2x USB-A 3.1 Gen 1, HDMI 1.4b, RJ-45, 3.5mm Audio |

# ⚙️ Kexts & Drivers Used

### Drivers
* `apfs_aligned.efi`
* `HfsPlus.efi`
* `OpenRuntime.efi`
* `ResetNvramEntry.efi`

### Kexts
* [Lilu](https://github.com/acidanthera/Lilu/releases) => Core patching framework
* [WhateverGreen](https://github.com/acidanthera/WhateverGreen/releases) => Intel UHD 620 graphics patching
* [VirtualSMC](https://github.com/acidanthera/VirtualSMC/releases) => Emulates the SMC chip (`SMCBatteryManager`, `SMCLightSensor`, `SMCProcessor`, `SMCSuperIO`)
* [ECEnabler](https://github.com/1Revenger1/ECEnabler/releases) => Battery status reading without ACPI battery patches
* [YogaSMC](https://github.com/zhen-zen/YogaSMC/releases) => ThinkPad SMC features & fan/sensor monitoring
* [AppleALC](https://github.com/acidanthera/AppleALC/releases) & `SimpleHDA` => Native audio support
* [itlwm](https://github.com/OpenIntelWireless/itlwm/releases) => Intel Wi-Fi support (requires HeliPort)
* [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/releases), `IntelBTPatcher` & [BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM/releases) => Intel Bluetooth support
* [IntelMausiEthernet](https://github.com/CloverHackyColor/IntelMausiEthernet) => Intel Ethernet LAN driver for macOS
* [NVMeFix](https://github.com/acidanthera/NVMeFix/releases) => Improved NVMe power management & compatibility
* [RestrictEvents](https://github.com/acidanthera/RestrictEvents/releases) => Blocks unwanted processes & handles compatibility patches
* [VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2/releases) => Keyboard, TrackPoint & Touchpad
* [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C/releases) (`VoodooI2CHID`) & `AlpsHID` => I2C Touchscreen & HID input support
* [BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) => Handler for brightness keys without DSDT patches (requires `Lilu`)
* [USBToolBox](https://github.com/USBToolBox/kext/releases) (`UTBDefault`) & `XHCI-unsupported` => USB port support
* [RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader/releases) & `RealtekCardReaderFriend` => Built-in SD Card Reader support

## Status

<details>
<summary><strong>✅ What's working</strong></summary>
<br/>

- [X] Touchscreen (I2C)
- [X] TrackPoint, Touchpad & Backlit Keyboard
- [X] Intel Wi-Fi & Bluetooth (`itlwm` + HeliPort)
- [X] Brightness & Volume Control Keys
- [X] Battery Information & Percentage
- [X] Audio (Headphone Jack & Internal Speakers)
- [X] USB Ports & Built-in Camera
- [X] Graphics Acceleration (Intel UHD 620)
- [X] Ethernet (RJ-45)
- [X] SD Card Reader
- [X] HDMI & USB-C Display Output
- [X] Dualbooting Windows / Linux (with OpenCore)

</details>

<details>
<summary><strong>⚠️ What's not working</strong></summary>
<br/>

- [ ] Safari DRM
- [ ] AirDrop & Continuity
- [ ] Fingerprint Reader (Disabled in BIOS)
- [ ] Sleep

</details>

## Credits
* [Acidanthera](https://github.com/acidanthera) for OpenCore and essential kexts.
* [lzhoang2801](https://github.com/lzhoang2801/OpCore-Simplify) for **OpCore-Simplify**.
* [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide.
