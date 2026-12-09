# MECHREVO Jiguang X16 · Hackintosh EFI

OpenCore EFI for running **macOS 15 Sequoia** on the MECHREVO 极光 X16 (firmware `GM6AR57C`) — a 12th-gen Intel HX gaming laptop with an NVIDIA RTX 40-series discrete GPU.

**English** | [中文说明](README.zh-CN.md)

> **Honest summary first**: this EFI gets a *bootable, audible, usable* macOS — but **not** a graphics-accelerated one. NVIDIA RTX 40 has no macOS driver and the UHD 770 iGPU is unsupported on Alder Lake-HX, so there is no Metal, no hardware video decode, no CUDA. Do not expect an editing or gaming machine.

---

## Hardware

| Component | Model |
| --- | --- |
| Laptop | MECHREVO 极光 X16 (firmware: `GM6AR57C`) |
| CPU | Intel Core i7-12800HX (8P + 8E, 24 threads) |
| dGPU | NVIDIA GeForce RTX 4070 Laptop 8 GB (**no macOS support**) |
| iGPU | Intel UHD 770 (**unsupported on HX platform**) |
| RAM | 16 GB DDR5-4800 |
| Storage | 1 TB NVMe |
| Wi-Fi / BT | Intel wireless (AirportItlwm + IntelBluetoothFirmware) |
| Ethernet | Realtek RTL8125 |
| Audio | Conexant codec, HD Audio controller `8086:7ad0` |
| SMBIOS used | `MacBookPro16,2` (board-id `Mac-5F9802EFE386AA28`) |

## Status

| Feature | State | Notes |
| --- | --- | --- |
| Boot | ✅ | OpenCore, graphical picker (OpenCanopy) |
| Display | ⚠️ | Framebuffer only via NullMoth driver — no Metal, no hw decode |
| Audio out / in | ✅ | VoodooHDA with patched PCI match (see below) |
| Wi-Fi | ✅ | AirportItlwm (Sequoia build) |
| Bluetooth | ✅ | IntelBluetoothFirmware + BlueToolFixup |
| Ethernet | ✅ | RTL812xLucy |
| Battery / brightness keys | ✅ | VirtualSMC + SMCBatteryManager + BrightnessKeys |
| Keyboard / trackpad | ✅ | VoodooPS2Controller + VoodooI2C |
| Sleep | ❌ | See *Known issues* |
| AirDrop / Handoff | ❌ | Intel Wi-Fi has no AirDrop |
| iMessage / FaceTime | ⚠️ | Requires your own valid SMBIOS — see below |

## What was patched by hand

1. **Audio** — `VoodooHDA_BL.kext` ships with `IOPCIPrimaryMatch = 0x7A508086`, which does not match this machine's controller (`8086:7ad0`). It is patched to `0x7A508086 0x7AD08086`; without this the kext never loads and macOS shows zero audio devices.
2. **USB** — `XhciPortLimit = true` is still enabled. Fine for installing and daily use, but you should map ports with USBToolBox and then turn it back off.
3. **NVIDIA** — NullMoth's driver package (3.3) is installed *inside macOS*, not in this EFI. The kexts live in `/Library/Extensions` after running its installer, so cloning this EFI alone will **not** give you a display on a fresh install.
4. **AMFI** — `AMFIPass.kext` + `-amfipassbeta` are used instead of the `amfi=0x80` boot argument. `amfi=0x80` disables AMFI globally and makes `tccd` silently deny every microphone / camera / screen-recording permission request (`CS_PLATFORM_BINARY set but not AppleSigned; prompt policy is Deny`). Don't add it back.

## SMBIOS is blank — you must fill it in

`config.plist → PlatformInfo → Generic` is delivered with placeholders:

```
SystemSerialNumber  C02XXXXXXXXXX
MLB                 XXXXXXXXXXXXXXXXX
SystemUUID          00000000-0000-0000-0000-000000000000
ROM                 00 00 00 00 00 00
```

Generate your own with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) or `macserial` for **MacBookPro16,2**:

```bash
macserial -m MacBookPro16,2 -n 5      # prints "SERIAL | MLB" pairs
```

Then set `ROM` to your **real** NIC MAC address (bytes, not base64 — OpenCore stores it as `<data>`), and disable *Private Wi-Fi Address* in macOS, otherwise the MAC macOS reports won't match your ROM.

Never reuse someone else's serial/MLB — it breaks iCloud and can lock out the real owner's device.

## Boot arguments

```
-v debug=0x100 keepsyms=1 -vi2c-force-polling ctrsmt=full nvfb=1 nvaccel=1
nvfbheads=4 -nvkmsnosmooth -amfipassbeta ipc_control_port_options=0
gfxrst=4 nvrmacpibl=1
```

Drop `-v debug=0x100 keepsyms=1` once you're happy with the install to get a clean boot.

## Known issues

**Sleep does not work.** `pmset -g log` reports:

```
Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep
```

and `Sleep Wake Failure` diagnostics confirm the failure happens in EFI, not in the kernel. The usual cause on this generation is the firmware offering **Modern Standby (S0ix)** instead of S3. If your BIOS exposes `Modern Standby` / `Sleep State`, set it to `S3` / `Disabled`. If it does not, disable sleep entirely:

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 womp 0 tcpkeepalive 0
sudo pmset -a disablesleep 1     # last resort: lid close no longer sleeps
```

**Boot requires the USB drive.** The internal ESP (`disk0s1`) is the Windows boot partition and is left untouched. Either keep booting from USB, or create a separate ~200 MB ESP for OpenCore.

**No graphics acceleration.** Animations may look smooth but there is no Metal. Video playback relies on the CPU.

## Included

- OpenCore with `OpenCanopy`, `OpenRuntime`, `HfsPlus`, `ResetNvramEntry`
- 24 kexts (Lilu 1.7.3, VirtualSMC 1.3.9, WhateverGreen 1.7.2, VoodooPS2 2.3.8, VoodooI2C 2.9.1, AirportItlwm 2.4.0, AMFIPass 1.4.1, VoodooHDA_BL 3.7.0, …)
- 9 SSDTs: `EC`, `GPI0`, `MCHC`, `PLUG-ALT`, `RTCAWAC`, `SBUS`, `USB-Reset`, `USBX`, `XOSI`

Third-party kexts remain under their own authors' licenses. This repository only collects them plus the configuration that makes them work on this specific laptop.

## License

Configuration files, ACPI tables and documentation in this repository are released under the [MIT License](LICENSE). The bundled kernel extensions and OpenCore binaries keep their upstream licenses — check each kext's `Info.plist` and its original repository before redistributing.

## Disclaimer

Use at your own risk. Flashing an EFI partition can render a machine unbootable — keep a Windows recovery USB around and know how to mount the ESP from another system before you start.
