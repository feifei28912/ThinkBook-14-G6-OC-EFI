# ThinkBook 14 G6 EFI (OpenCore)

OpenCore EFI for **Lenovo ThinkBook 14 G6 (i5-13500H, Raptor Lake-H)** running macOS.

This EFI is the working result of a long tuning process focused on modern standby (S0ix / SLP_S0) and HiDPI wake-from-sleep. It reaches **PC10 97%, CC7 99%, SLP_S0 ~99% (S0i3.0 ~97%)** on long sleeps.

## ⚠️ Before you use this

**Three codes (三码) have been cleared for privacy.** `OC/config.plist` has empty `SystemSerialNumber`, `MLB`, `SystemUUID` and a zeroed `ROM`. You **must generate your own valid three codes** (e.g. with [OpenCore Configurator / GenSMBIOS](https://github.com/badgear/openscore-configurator)) before booting, otherwise iMessage / App Store / FaceTime will not work. This EFI is provided as a **configuration reference** — hardware differs per machine, so expect to adjust kexts and patches.

## Hardware

| Component | Detail |
|---|---|
| CPU | Intel Core i5-13500H (RPL-H, 14-core) |
| iGPU | Intel Iris Xe (8086:A7A0) |
| LAN | Intel I219 (IntelMausiEthernet) |
| Wi-Fi / BT | Intel CNVi AX201-class (8086:51F1), AirportItlwm + IntelBTPatcher |
| Audio | ALC257 (AppleALC + SimpleHDA) |
| Trackpad | I2C / GPIO (VoodooI2C + VoodooRMI + DeepIdleInputWake) |

## Key points of this build

- **S0ix / SLP_S0**: uses [S0ixStandby](https://github.com/labrouss/S0ixStandby) with boot-args `-s0ixd3 -s0ixpcidump -s0ixlans0ix -s0ixlanphyreach -s0ixwifipm -s0ixhdapm s0ixhdapg=0`, plus `-s0ixpwrbtnwake -s0ixecwake -s0ixl12 -s0ixclkpm -s0ixacnortc` etc. See the S0ixStandby [issue #28](https://github.com/labrouss/S0ixStandby/issues/28) for the full diagnosis path (PC2 99% → PC10 97% → SLP_S0 99%).
- **HiDPI wake black-screen fix**: custom-patched WhateverXe (from upstream commit `c89d456`) that fixes DC9 teardown/restore for scaled HiDPI.
- **Battery**: `SSDT-BATFULL` reports full at ≥98% to suppress the AC gauging-calibration dark wake; it pins the displayed percentage near full, so read real charge from `ioreg -r -c AppleSmartBattery | grep AppleRawCurrentCapacity`.
- **CPU topology**: `CpuTopologyRebuild` + `ctrsmt=full` keep P/E cores correct. Do **not** enable `CPUFriendDataProvider` — it breaks S0ix on this machine.
- ** lid wake**: the stock `SSDT-LIDWAKE` targets `\_SB.LID` but this laptop's device is `\_SB.LID0`, so it is currently a no-op. Left disabled in practice; opening the lid does not wake (press power button).

## Credits

- [OpenCore / Acidanthera](https://github.com/acidanthera) — Lilu, WhateverGreen, AppleALC, VirtualSMC, IntelMausi, etc.
- [labrouss/S0ixStandby](https://github.com/labrouss/S0ixStandby) — modern standby driver and the methodical help in issue #28.
- [b00t0x/CpuTopologyRebuild](https://github.com/b00t0x/CpuTopologyRebuild), [DeepIdleInputWake], WhateverXe contributors.

Use at your own risk.
