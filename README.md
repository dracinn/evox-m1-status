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
| **Recovery graphics on simpledrm** | ✅ **working** | `Atomic Commit succeed / Using drm graphics` — two upstream minuitwrp gaps fixed, see below |
| ESP vfat log persistence | ✅ working | plain files readable from macOS — no forensic extraction needed |
| **OrangeFox full UI** | ✅ **working** | renders on internal panel, fully interactive — slider, settings navigation, clean shutdown all confirmed on hardware (Dec 4, v25) |
| Input (UI navigation) | ✅ working | slider + settings navigation confirmed in OrangeFox on hardware |
| USB host (kernel) | ✅ **working** | both ports: xhci registered, devices enumerate, mass storage bound (Dec 4 — see USB saga below) |
| USB mass storage in recovery | ✅ **working** | flash drives + hub downstream devices enumerate as sda/sdb/sdc; usb-otg in Mount page |
| USB SuperSpeed lanes | ⚠️ pending | everything at USB2 speeds — USB3 lanes route through the crossbar mux, activation path under investigation |
| USB gadget (adb/mtp) | ❌ pending | needs DWC3 dual-role config fix |
| Android HALs (graphics/audio/etc) | ❌ not started | Mesa prebuilts staged, not yet validated |
| Userdata/metadata filesystems | ❌ unformatted | blank partitions, formattable by design |

## Recovery bring-up: bugs found and fixed (Dec 4)

Each boot peeled exactly one layer. In order:

1. **Pixel format mismatch** — minuitwrp's compile-time options never produce `DRM_FORMAT_XRGB8888`, the only format simpledrm accepts. Patched the RGBX path: `XRGB8888` + `GGL_BGRA` (memory byte order B,G,R,X matches the UEFI framebuffer).
2. **Qualcomm plane-count gate** — minuitwrp's DRM backend defaults to `number_of_lms = 2` (Snapdragon dual LayerMixer), corrected only when an SDE "topology" property blob exists — which non-Qualcomm devices never have. simpledrm exposes exactly 1 plane; the gate `count_planes < number_of_lms` silently returned NULL, cascading to a null-graphics SIGSEGV. Fixed: default to 1 LM; SDE topology still overrides on real Qualcomm hardware.
3. **Wrapper recursion / missing binary** — device-overlay copies can't express "rename the built binary"; the real recovery ELF was being clobbered out of the ramdisk entirely. Fixed in post-build patching (real binary pulled from build intermediates).
4. **cpio namesize corruption** — injection surgery must recompute header fields per entry; desynchronized streams kill boot before userspace.
5. **No fbdev fallback possible** — kernel intentionally lacks the legacy fbdev device interface; `/proc/fb` is empty even though the kernel-internal console registers. DRM is the only graphics path — good, it's the modern one.
6. **ashmem/memfd** — kernel correctly ships no legacy ashmem (`CONFIG_ASHMEM` off, upstream deprecated). libcutils' memfd detection demands ashmem-ioctl-on-memfd compat, which is a GKI-only kernel patch — forcing the memfd path (plain memfd_create+ftruncate+seals is all consumers need).

All source fixes live as git patches in `evox-build-infra/tools/build/patches/`, applied post-sync by `fox-build.sh`. Both `graphics_drm.cpp` fixes are upstream-quality corrections — minuitwrp has never run on non-Qualcomm DRM before.

## USB bring-up: the silent-chain investigation (Dec 4)

USB showed total silence — zero probe attempts despite correct drivers, dtbs and compatibles. The unpeeling:

1. **Config architecture mismatch** — the aurora reference kernel loads the entire USB chain as *modules* from its rootfs; our module-less boot chain needs every probe-critical driver built-in. Anything `=m` simply never exists for us.
2. **The linchpin: `nvmem-apple-efuses`** — the ATC PHY reads per-device calibration from efuses at probe time; with efuses modular the phy deferred forever *silently*, and dwc3 (which takes reset+phys from the phy) never started. Flipping the Aurora initramfs module set to built-in woke the chain layer by layer.
3. **Apple's deliberate lazy-start design** — `dwc3-apple` probe returning 0 starts *nothing*: the core waits in runtime suspend for a cable-connect event delivered through the typec PD chain. No PD controllers → no doorbell → no xhci, by design.
4. **One misnamed Kconfig symbol** — the PD controllers (tps6598x/cd321x) defer on the typec mux provider, which is the apple display crossbar. Fragment entry used a guessed name (`MUX_APPLE_DISPLAY_CROSSBAR`) that kconfig silently dropped; the real symbol is `MUX_APPLE_DPXBAR`. One word — the entire difference.
5. **Recovery build shadowing** — an impostor `recovery` file in the device overlay shadowed the real binary before `BOARD_RECOVERY_IMAGE_PREPARE` could preserve it; combined with `rsync -a` lacking `--delete`, the poisoned artifact replicated into every build. Fixed at the source, in git.

Result: full mass-storage path operational — hub downstream enumeration included. OrangeFox can flash images from a USB stick on Apple Silicon.

## Infrastructure

- **ESP vfat logging**: recovery wrapper harvests kmsg+recovery.log to `ESP:/evox/log/` — plain files, macOS-readable, no dd/strings forensics. Fallback: metadata partition as dedicated diag partition.
- **Bidirectional sync discipline**: device tree flows local git → VM; workspace (93GB fox tree + build cache) mirrors VM → local before any teardown (`mirror-pull.sh`, auto-run by `down.sh`).
- **Multi-device architecture**: three inheritance layers (apple-silicon-common → t8103 family → per-device deltas) documented in `evox-device-apple-m1/docs/multi-device-architecture.md`.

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

## Repo boundary

This repo owns **narrative project state** (what happened, what works, what's next). Interface contracts belong in apple-silicon-multios; user-facing docs in evox-apple-silicon. Link, don't duplicate.
