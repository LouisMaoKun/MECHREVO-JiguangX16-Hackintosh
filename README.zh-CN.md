# 机械革命 极光 X16 · 黑苹果 EFI

适用于 **macOS 15 Sequoia** 的 OpenCore 配置，对应机型是机械革命 极光 X16（固件 `GM6AR57C`），12 代 Intel HX 平台、NVIDIA RTX 40 系独显的游戏本。

> **先把话说在前面**：这套 EFI 能装出**能开机、能出声、能日常用**的 macOS，但**不是**一台有图形加速的机器。RTX 40 系在 macOS 上没有驱动，i7-12800HX 的 UHD 770 核显在 HX 平台也不被支持，所以没有 Metal、没有硬件解码、没有 CUDA。别指望拿它剪片或打游戏。

---

## 硬件

| 部件 | 型号 |
| --- | --- |
| 笔记本 | 机械革命 极光 X16（固件型号 `GM6AR57C`） |
| CPU | Intel Core i7-12800HX（8P + 8E，24 线程） |
| 独显 | NVIDIA GeForce RTX 4070 Laptop 8 GB（**macOS 不支持**） |
| 核显 | Intel UHD 770（**HX 平台不支持**） |
| 内存 | 16 GB DDR5-4800 |
| 硬盘 | 1 TB NVMe |
| 无线 / 蓝牙 | Intel 网卡（AirportItlwm + IntelBluetoothFirmware） |
| 有线网卡 | Realtek RTL8125 |
| 声卡 | Conexant codec，控制器 `8086:7ad0` |
| 使用的机型 | `MacBookPro16,2`（board-id `Mac-5F9802EFE386AA28`） |

## 功能状态

| 功能 | 状态 | 说明 |
| --- | --- | --- |
| 引导 | ✅ | OpenCore，图形化启动菜单（OpenCanopy） |
| 显示 | ⚠️ | 靠 NullMoth 驱动只做画面输出 —— 无 Metal，无硬解 |
| 声音输出 / 输入 | ✅ | VoodooHDA，需改 PCI 匹配（见下） |
| Wi-Fi | ✅ | AirportItlwm（Sequoia 版） |
| 蓝牙 | ✅ | IntelBluetoothFirmware + BlueToolFixup |
| 有线网络 | ✅ | RTL812xLucy |
| 电池 / 亮度键 | ✅ | VirtualSMC + SMCBatteryManager + BrightnessKeys |
| 键盘 / 触控板 | ✅ | VoodooPS2Controller + VoodooI2C |
| 睡眠 | ❌ | 见「已知问题」 |
| 隔空投送 / 接力 | ❌ | Intel 网卡不支持 AirDrop |
| iMessage / FaceTime | ⚠️ | 需自己生成有效三码 |

## 手工改过的地方

1. **声卡** —— `VoodooHDA_BL.kext` 原版 `IOPCIPrimaryMatch = 0x7A508086`，和本机控制器（`8086:7ad0`）对不上，永远不加载，系统里一个音频设备都没有。已改为 `0x7A508086 0x7AD08086`。
2. **USB** —— `XhciPortLimit = true` 目前仍然开着。装机和日常使用没问题，但建议用 USBToolBox 定制端口后改回 `false`。
3. **NVIDIA** —— NullMoth 的驱动包（3.3）是装在 **macOS 系统里**的，不在这个 EFI 里。跑完它的安装脚本后 kext 落在 `/Library/Extensions`，所以只克隆这份 EFI 去全新安装，是出不来画面的。
4. **AMFI** —— 用的是 `AMFIPass.kext` + `-amfipassbeta`，**不要**加 `amfi=0x80`。后者会全局关掉 AMFI，导致 `tccd` 对麦克风、摄像头、屏幕录制一律静默拒绝，日志原文是：

   ```
   CS_PLATFORM_BINARY set but not AppleSigned; prompt policy is Deny
   ```

## 三码是空的，必须自己填

`config.plist → PlatformInfo → Generic` 里是占位值：

```
SystemSerialNumber  C02XXXXXXXXXX
MLB                 XXXXXXXXXXXXXXXXX
SystemUUID          00000000-0000-0000-0000-000000000000
ROM                 00 00 00 00 00 00
```

用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 `macserial` 生成属于你自己的一组，机型选 **MacBookPro16,2**：

```bash
macserial -m MacBookPro16,2 -n 5      # 输出 "序列号 | MLB" 配对
```

然后把 `ROM` 填成你**真实网卡的 MAC 地址**（是字节，不是 base64；OpenCore 里存成 `<data>`），并在 macOS 里关掉 Wi-Fi 的「私有 Wi-Fi 地址」，否则系统报给苹果的 MAC 和 ROM 对不上。

**不要用别人的序列号和 MLB** —— 会互相顶掉 iCloud，还可能锁死真实机主的设备。

## 启动参数

```
-v debug=0x100 keepsyms=1 -vi2c-force-polling ctrsmt=full nvfb=1 nvaccel=1
nvfbheads=4 -nvkmsnosmooth -amfipassbeta ipc_control_port_options=0
gfxrst=4 nvrmacpibl=1
```

装好之后可以把 `-v debug=0x100 keepsyms=1` 去掉，开机会干净很多。

## 已知问题

**睡眠不可用。** `pmset -g log` 会报：

```
Failure during sleep: 0x0000001F : EFI/Bootrom Failure after last point of entry to sleep
```

诊断报告 `Sleep Wake Failure` 也确认失败发生在 EFI 层而不是内核。这一代机器最常见的原因是固件用的是 **Modern Standby（S0ix）**，而 macOS 只认 S3。如果 BIOS 里有 `Modern Standby` / `Sleep State`，改成 `S3` 或 `Disabled`。如果没有这个选项，就直接关掉睡眠：

```bash
sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0 powernap 0 womp 0 tcpkeepalive 0
sudo pmset -a disablesleep 1     # 兜底：合盖也不再睡
```

**必须插 U 盘启动。** 内置 ESP（`disk0s1`）是 Windows 的引导分区，没有动。要么一直插着 U 盘启动，要么单独划一个 200 MB 左右的 ESP 放 OpenCore。

**没有图形加速。** 动画看起来是顺的，但没有 Metal。视频播放全靠 CPU。

## 包含内容

- OpenCore + `OpenCanopy`、`OpenRuntime`、`HfsPlus`、`ResetNvramEntry`
- 24 个 kext（Lilu 1.7.3、VirtualSMC 1.3.9、WhateverGreen 1.7.2、VoodooPS2 2.3.8、VoodooI2C 2.9.1、AirportItlwm 2.4.0、AMFIPass 1.4.1、VoodooHDA_BL 3.7.0 等）
- 9 个 SSDT：`EC`、`GPI0`、`MCHC`、`PLUG-ALT`、`RTCAWAC`、`SBUS`、`USB-Reset`、`USBX`、`XOSI`

第三方 kext 的版权归各自作者，许可证见各 kext 的 `Info.plist` 与原始仓库。本仓库只负责把它们和让它们在这台机器上跑起来的配置放在一起。

## 许可证

本仓库中的配置文件、ACPI 表和文档采用 [MIT 许可证](LICENSE)。随附的内核扩展（kext）与 OpenCore 二进制保留各自的原始许可证 —— 二次分发前请查看每个 kext 的 `Info.plist` 和对应上游仓库。

## 免责声明

风险自负。改 EFI 分区可能让机器彻底开不了机 —— 动手前先准备一个 Windows 恢复 U 盘，并确认自己知道怎么从另一台机器挂载 ESP。
