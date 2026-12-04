# Evolution X on Apple Silicon — Project Status Hub

**Bare-metal Android (Evolution X / Android 17) running on MacBookAir10,1 — Apple M1 (j313 / t8103).**

This repo is the central project-state tracker for the port. It exists to communicate progress and anchor development discussion — the code lives in the sibling repos linked below. **Issues and Discussions here are the place for design questions, bring-up planning, and debugging threads that span repos.**

## Current phase: OrangeFox recovery bring-up

The Android boot core is proven. We are now bringing up OrangeFox recovery as the keyboard-driven installer console — the foundation for a native Android-device-style install flow.

## Status dashboard

| Layer | State | Notes |
|---|---|---|
| Boot chain (m1n1 → u-boot → limine) | ✅ working | kernel + initramfs loaded directly |
| Custom kernel 7.3.0+ | ✅ working | asahi-derived, armv8.5a, DCP display driver built-in |
| NVMe storage + GPT partitions | ✅ working | system/vendor/metadata/userdata correctly named |
| Android first-stage mount | ✅ solved | see [boot lessons](docs/boot-chain-lessons.md) |
| Switchroot | ✅ solved | clean mount-table requirement |
| Second-stage init as real PID 1 | ✅ survives indefinitely | services crashloop — expected without HALs |
| SPI keyboard input | ✅ working | evdev, in kernel |
| OrangeFox recovery build | ✅ real artifact | full userspace, `recovery.img` + flashable zip |
| OrangeFox recovery on hardware | 🔶 crashlooping | binary SIGABRTs ~1s after start — under active diagnosis, suspected DRM/display init |
| USB host (kernel) | ❌ broken | `dwc3-apple: Failed to get reset control` — no adb/USB storage in booted OS |
| Display pipeline | ❓ unproven | kernel console works (simplefb); KMS/minui untested |
| Android HALs (graphics/audio/etc) | ❌ not started | Mesa prebuilts staged, not yet validated |
| Userdata/metadata filesystems | ❌ unformatted | blank partitions, formattable by design |

## The native-device vision (where this is going)

The end goal is not "Linux install that also boots Android" — it's a **native Android device experience**:

- m1n1 as boot-ROM analog, **u-boot as the fastboot-capable bootloader** (exactly like a phone's aboot)
- **fastboot over USB-C** for image flashing — developer install path, like a Pixel
- **OrangeFox recovery as the installer** — format, flash zips, exactly the phone ROM flow
- Clean Android-native GPT layout: `boot`, `recovery`, `system`, `vendor`, `userdata`, `metadata` — no Linux distro anywhere in the boot path
- EvoX build produces standard artifacts (`boot.img`, `system.img`…) — flashing them is the whole install

See [docs/roadmap-native-device.md](docs/roadmap-native-device.md).

## The repos

| Repo | Role |
|---|---|
| [evox-m1-manifest](https://github.com/dracinn/evox-m1-manifest) | repo manifest — the Android 17 tree + Apple Silicon layer |
| [evox-device-apple-m1](https://github.com/dracinn/evox-device-apple-m1) | device tree — j313 products, BoardConfigs, recovery config |
| [evox-kernel-apple-m1](https://github.com/dracinn/evox-kernel-apple-m1) | kernel — asahi-derived 7.3.x, Android-required drivers built-in |
| [evox-build-infra](https://github.com/dracinn/evox-build-infra) | build infrastructure — cloud VM orchestration, build pipelines |

## Docs

- [Boot chain lessons](docs/boot-chain-lessons.md) — the hard-won knowledge: uevents, PARTNAME, boot_devices, switchroot
- [Hardware map](docs/hardware-map.md) — partition layout, devices, what works on the machine
- [Recovery bring-up](docs/recovery-bringup.md) — OrangeFox build state, the crashloop investigation, logging architecture
- [Roadmap: native device](docs/roadmap-native-device.md) — the install architecture we're building toward
- [Build infrastructure](docs/build-infrastructure.md) — cloud VM, pipelines, how artifacts get made
