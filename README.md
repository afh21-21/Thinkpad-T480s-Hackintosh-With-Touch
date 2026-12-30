# Lenovo ThinkPad T480s (Touchscreen) — OpenCore EFI

OpenCore EFI configuration built specifically for the **Lenovo ThinkPad T480s (Touchscreen Edition)**, generated and customized using [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify).

> **Security Note:** Please generate your own unique SMBIOS (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before using this EFI.

## 💻 Hardware Specifications
| Component | Details |
| :--- | :--- |
| **Model** | Lenovo ThinkPad T480s (Touchscreen Edition) |
| **Display** | FHD Touchscreen (I2C) |
| **Ethernet** | Intel Ethernet |
| **Wi-Fi & BT** | Intel Wireless (`itlwm` / IntelBluetooth) |
| **Card Reader** | Realtek Card Reader |

## ⚙️ Drivers & Kexts
### Drivers
* `apfs_aligned.efi`
* `HfsPlus.efi`
* `OpenRuntime.efi`
* `ResetNvramEntry.efi`

### Kexts
* **Core & Graphics:** `Lilu`, `WhateverGreen`, `RestrictEvents`, `NVMeFix`
* **SMC & Power:** `VirtualSMC`, `SMCBatteryManager`, `SMCLightSensor`, `SMCProcessor`, `SMCSuperIO`, `ECEnabler`, `YogaSMC`
* **Input & Touch:** `VoodooPS2Controller`, `VoodooI2C` + `VoodooI2CHID`, `AlpsHID`, `BrightnessKeys`
* **Audio:** `AppleALC`, `SimpleHDA`
* **Network & BT:** `IntelMausiEthernet`, `itlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher`, `BlueToolFixup`
* **USB & Card Reader:** `USBToolBox` + `UTBDefault`, `XHCI-unsupported`, `RealtekCardReader`, `RealtekCardReaderFriend`

## 📊 Status

### ✅ What's Working
- [x] Touchscreen (I2C)
- [x] Trackpad, TrackPoint & Keyboard
- [x] Intel Wi-Fi & Bluetooth (`itlwm` / HeliPort)
- [x] Ethernet
- [x] Audio (Speakers & Headphone Jack)
- [x] Brightness & Volume Keys
- [x] Battery Percentage & Power Info
- [x] Card Reader
- [x] USB Ports

### ⚠️ What's Not Working
- [ ] **Safari DRM** (Use Chrome/Firefox for Netflix, Apple TV+, etc.)
- [ ] **AirDrop & Continuity** (Intel Wi-Fi hardware limitation)
- [ ] **Fingerprint Reader** (Disabled in BIOS)
- [ ] **Sleep** (Currently not working properly)

## 📝 Configuration Notes
* The `OC/ACPI` directory is currently empty. If you want to fix **Sleep**, consider adding proper SSDTs (`SSDT-PLUG`, `SSDT-EC-USBX`) and creating a custom USB map to replace `UTBDefault.kext`.
* Both `VoodooI2C` and `VoodooPS2Controller` include `VoodooInput.kext` inside their `PlugIns/` folders. Ensure only **one** instance is enabled (`Enabled = True`) in `config.plist`.

## 🙏 Credits
* [Acidanthera](https://github.com/acidanthera) for OpenCore and kexts.
* [lzhoang2801](https://github.com/lzhoang2801/OpCore-Simplify) for **OpCore-Simplify**.
* [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide.
