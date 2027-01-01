# SukiSU S24 — Manager

SukiSU Nova Manager and userspace source for the **Galaxy S24 Exynos (SM-S921B / e1s)** project.

## Features

- ARM64 (aarch64) userspace targeting UAPI 7.
- Miuix interface selected by default.
- Matching ksud userspace daemon.
- APK signing integrated into the main project's release build.

## Kernel integration

The matching kernel adds SukiSU Nova and SUSFS, enables BBR as default TCP congestion control and NAT66 via legacy ip6tables, and changes the default ZRAM compressor to ZSTD. These changes are in the [kernel project](https://github.com/x1colegal/SukiSU-S24-Kernel/tree/ezif), not in the Manager itself.

EZIF is the confirmed working firmware. Newer One UI 9.0 firmware versions may work, but compatibility has not been tested or confirmed. Keep a backup and a working recovery method.

## Source layout

- `manager/`: Android Manager application.
- `userspace/`: Rust userspace components, including ksud.
- `uapi/`: shared userspace API definitions.
- `external/`: bundled dependencies.

## Building

The [main EZIF workflow](https://github.com/x1colegal/SukiSU-S24/actions/workflows/build_ezif_sukisu.yml) builds the ARM64 Rust userspace and Android application, signs the APK, verifies its certificate and binds the matching kernel to that certificate. A locally signed APK is not necessarily accepted by the published kernel.

## Downloads

Download [SukiSU-S24 v1.0](https://github.com/x1colegal/SukiSU-S24/releases/tag/v1.0) or browse [all releases](https://github.com/x1colegal/SukiSU-S24/releases/). The v1.0 release uses [Build #81](https://github.com/x1colegal/SukiSU-S24/actions/runs/52434087708).

Install the Manager from the same release as the kernel. This repository does not contain the kernel source.

## Repositories

| Repository | Purpose |
| --- | --- |
| [SukiSU-S24](https://github.com/x1colegal/SukiSU-S24) | Build automation, packaging and releases |
| [SukiSU-S24-Kernel](https://github.com/x1colegal/SukiSU-S24-Kernel/tree/ezif) | Integrated EZIF kernel source |
| [SukiSU-S24-Manager](https://github.com/x1colegal/SukiSU-S24-Manager) | Manager and userspace source |

## Credits and licensing

Original Samsung EZIF source: [Samsung Open Source](https://opensource.samsung.com/) via [dx4m's exact EZIF commit](https://github.com/dx4m/android-kernel-samsung-e1s/commit/dbb1ce47f0ea615acb2a8e70555c5347206016c6).

Based on [dx4m's Samsung kernel](https://github.com/dx4m/android-kernel-samsung-e1s), [SukiSU Nova](https://github.com/SukiSU-Nova/SukiSU-Nova), [SUSFS](https://gitlab.com/simonpunk/susfs4ksu) and [dx4m's build scripts](https://github.com/dx4m/kernel-buildscript-e1s). Original licenses and copyright notices apply. Independent project, not affiliated with Samsung or upstream SukiSU Nova.
