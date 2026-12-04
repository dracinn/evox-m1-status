# OrangeFox recovery bring-up

## Why recovery first

Recovery is the installer console for the native-device vision: keyboard-driven,
can format partitions, flash zips, and run bootchain payloads against the ESP.
It also has inherently better observability than the Android boot — no switchroot,
userspace stays in ramdisk.

## Build pipeline status: SOLVED

`OrangeFox-R12.0-Unofficial-j313.img` builds cleanly on the cloud VM in ~2min
(incremental). fox_16.0 manifest (Android 16 base, 226GB tree). Fixes that were needed:

1. `DEVICE_PATH` derivation in twrp_j313.mk — must be explicit `device/apple/m1/j313`
2. `armv8-5a` unknown to Android 16 soong — downgraded to `armv8-2a` in fox staging only
3. `landscape_hdpi` theme absent in fox 16.0 branch — using `portrait_hdpi` for now
4. **`base.mk` + `core_64_bit_only.mk` must be inherited** in device-j313.mk or the
   product has no userspace at all (hollow 2-minute "successful" builds)
5. **`BOARD_RECOVERYIMAGE_PARTITION_SIZE` must be set** or the recoveryimage target
   never wires into the ninja graph — same hollow result
6. `lunch twrp_j313-bp2a-userdebug` — release component required; piping lunch into
   tail loses the environment (subshell bug — never pipe lunch)

## Hardware boot state: crashloop under diagnosis

Boot: limine entry `OrangeFox Recovery` = proven kernel + extracted fox ramdisk.
Boots deep: init healthy, ueventd works, **vendor partition mounts**, services run.
But the `recovery` binary SIGABRTs ~1s after start, restarts forever. No UI.

Prime suspect: **minui DRM/KMS init failure** — this TWRP uses `drmModeGetResources`
atomic modesetting, needs working `/dev/dri/card0`. Kernel has `CONFIG_DRM_APPLE=y`
built-in but the DCP pipeline is unproven in practice.

## The logging architecture (foxlog)

Hard power-cuts are firmware-level on Apple Silicon — no clean-shutdown hooks exist.
Design instead makes logs not care: stream continuously to raw partitions:

- `/proc/kmsg` → `/dev/nvme0n1p10` (metadata, raw, no filesystem)
- `/tmp/recovery.log` → `/dev/nvme0n1p11` (userdata, blank)
- recovery binary stdout/stderr → kmsg via wrapper script (`recovery.real`)

Harvest from macOS:
```bash
sudo dd if=/dev/rdisk0s10 bs=1m count=32 2>/dev/null | strings > fox-kmsg.txt
sudo dd if=/dev/rdisk0s11 bs=1m count=64 2>/dev/null | strings > fox-recovery.txt
```

Iteration history: v1 died at `on init` (nvme nodes don't exist yet — ueventd
coldplug race), v2 same, v3 added wait loop but service never started —
`init.recovery.m1.rc` import chain unreliable in practice. v5 (current): service
injected directly into `init.recovery.service.rc` + recovery binary wrapped.
