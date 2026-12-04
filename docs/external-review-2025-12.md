# External architecture review (Dec 2025)

A detailed third-party audit of the project repos and docs. Raw source: ChatGPT
conversation shared by the project owner. This document captures the audit's key
findings, the maintainer's verdict on each, and resulting action items.

## Audit methodology note
The reviewer inspected the public repos and status docs, then produced: feasibility
analysis, recovery-crash debugging methodology, boot-chain critique, partition-layout
review, Mesa integration review, and milestone re-ordering. Overall verdict: "you're
building a real device port; preserve the existing architecture rather than restart."

## Findings and verdicts

### 1. Recovery SIGABRT — don't rebuild blindly; capture the trace first
**Audit**: isolate the crash with four independent DRM tests before more OrangeFox
rebuilds: (a) /dev/dri/card0 existence, (b) drmModeGetResources(), (c) dumb-buffer
alloc+map, (d) modeset/page-flip. CONFIG_DRM_APPLE=y proves compilation, not a
functioning DCP pipeline. Also test a framebuffer (fbdev) fallback path, since
simplefb exists regardless of DCP state.

**Verdict**: correct and already aligned — the v5 image (deployed) captures the
crash trace at process level via the recovery wrapper. The four-way DRM split is
the right taxonomy and a static `drm-probe` diagnostic binary is planned for the
next iteration. fbdev fallback: minuitwrp in the fox 16.0 tree is DRM-backed;
a fbdev-variant build is the contingency if DRM proves broken. Note: the kernel
console text *does* render, which means a scanout path of some kind is alive —
simplefb at minimum — so a total display-pipeline failure is unlikely.

### 2. Two build profiles — keep limine until native boot is validated
**Audit**: BoardConfig currently describes kernel+initramfs as EFI-loadable
artifacts while the roadmap expects standard Android images. Introduce explicit
"development boot" (limine chain) vs "native-device boot" (boot.img + U-Boot)
profiles. Don't delete limine until the new path is independently proven.

**Verdict**: accepted. This is now the stated policy — see roadmap doc update.
The limine chain is the dev harness, not scaffolding to demolish early.

### 3. Partition layout reconciliation
**Audit**: physical vendor partition is 262MB but BoardConfig allocates 1GB —
must reconcile before installation. Raw-partition diagnostic logging must be
retired before formatting userdata/metadata as ext4. Production layout should
use dynamic partitions inside `super` (system/vendor/product/system_ext) plus
boot/recovery/vendor_boot/dtbo/vbmeta/misc/metadata/userdata.

**Verdict**: correct on all counts, with one nuance: the current 262MB vendor
partition simply reflects the current small erofs vendor image — neither size is
a commitment; the GPT will be relaid out wholesale for native-device install and
sized then. Raw logging is explicitly a bring-up-only mechanism and its retirement
is a pre-install checklist item. Dynamic partitions in `super` adopted as the
production target; discrete partitions remain correct for bring-up.

### 4. USB: separate host mode from gadget/peripheral mode
**Audit**: CONFIG_USB_CONFIGFS + functionfs help Android gadget functions (adb) but
don't fix the documented dwc3 host reset failure. Test host and peripheral paths
independently.

**Verdict**: correct framing, sharpened here: the dwc3 reset failure is in the
kernel host-mode initialization. Two independent consequences: (a) U-Boot fastboot
never touches the Linux kernel USB stack at all — it depends only on U-Boot's own
dwc3 peripheral support on t8103, which is the real open research item;
(b) kernel-side, the gadget path shares the same physical dwc3 controller, so
peripheral mode may or may not work even if host init is broken — a kernel driver
investigation, not a config one.

### 5. Mesa artifact contract
**Audit**: cross-compilation success is not evidence of Android usability. Add an
artifact manifest (hashes, ELF arch, SONAME, DT_NEEDED), NDK/API validation, and
runtime EGL init tests. Separate mesa-validation milestone ending in SurfaceFlinger
composition on hardware.

**Verdict**: accepted as the milestone definition; work is sequenced after
recovery + framework boot since nothing can consume Mesa until then.

### 6. Kernel: Aurora-base + minimal Android patch queue, not GKI-first
**Audit**: keep Android-specific changes as small audited patches over Aurora;
GKI/ACK migration is a future investigation, not a first-release requirement.
Android 17 kernel-requirements audit must be authoritative.

**Verdict**: matches existing project policy — no change.

### 7. Milestone re-ordering
**Audit order**: (1) recovery diagnostics complete, (2) Android framework boot
(second-stage init, service crashloops, servicemanager, zygote, system_server),
(3) graphics validation, (4) native-device boot packaging, (5) hardware
integration, (6) EvoX release hardening.

**Verdict**: accepted in substance. One deliberate deviation retained: fastboot-in-
U-Boot validation runs as a *parallel research spike* rather than waiting for
milestone 4, because it's a binary feasibility question that shapes the install
architecture — cheap to answer early, expensive to discover late.

### 8. Severed Chains port as a graphics-validation reference
**Audit**: the owner's ANGLE/GLES dispatch work (gl_jni.cpp, GlesCompat.java)
demonstrates runtime GLES-capability detection and backend-isolation techniques
directly reusable for validating Mesa-on-Android. ANGLE itself is a compatibility
layer, not the M1 driver target — Mesa Asahi is.

**Verdict**: correct; noted as reference material for the graphics-validation
milestone, no action now.

## Action items adopted
- [x] v5 recovery image with process-level crash capture (deployed)
- [ ] drm-probe static diagnostic binary in recovery ramdisk (next iteration)
- [ ] fbdev-fallback recovery build variant prepared as contingency
- [ ] Build profiles formalized in device repo (dev-boot vs native-boot)
- [ ] U-Boot fastboot peripheral-mode feasibility spike (parallel, timeboxed)
- [ ] Raw-partition logging retirement added to pre-install checklist
- [ ] Dynamic-partition `super` layout adopted as production target in roadmap
- [ ] Mesa artifact contract + validation harness (milestone 3 deliverable)
