# Boot chain lessons — how Android boot was solved on t8103

Hard-won knowledge from the first-stage mount saga. Read this before touching boot config.

## The boot chain

```
Apple boot ROM → m1n1 → u-boot → limine → Image + initramfs → Android init
```

No Android boot.img is consumed by the chain — limine loads kernel and initramfs
directly. boot.img format matters only as a build artifact/packaging question.

## The three coupled requirements for first-stage mount

Android first-stage init waits for fstab partition devices by watching uevents.
All three of these must be correct simultaneously — a failure mode that cost
six ramdisk iterations to fully understand:

1. **fstab must use `/dev/block/by-name/<part>` paths**, not direct device nodes.
   The wait-set is built from fstab path basenames. Uevents report the GPT
   `PARTNAME` (`system`, `vendor`, …) — when PARTNAME is non-empty the
   basename fallback in `HandleUevent` never fires, so a wait-set containing
   `nvme0n1p8` can never match uevents reporting `system`.

2. **`androidboot.boot_devices` must include the `soc/` prefix**:
   `androidboot.boot_devices=soc/27bcc0000.nvme,690000000.pcie`
   The matching code strips `/devices/platform/` from sysfs paths, leaving
   `soc/27bcc0000.nvme`. Without the prefix nothing counts as a boot device.

3. **`/dev/block/by-name/` symlinks only exist for boot devices** — so #2 is
   load-bearing for the mount itself, not just the wait.

## Switchroot: clean mount table required

`SwitchRoot()` MS_MOVEs **every** mount into the new root. Any mount whose path
doesn't exist in the read-only erofs system image kills init at the final step
of first stage — including diagnostic mounts. This is how the v10 boot died:
perfectly healthy, killed by its own instrumentation (`/dbg/esp`).

## PID 1 is required for second stage

`SetupCgroups` hard-requires being the init process. Supervised-child debugging
architectures (init as a child of a wrapper shell) reach second stage but every
service then fails, and `apexd-bootstrap` is `reboot_on_failure` → instant reboot.
The fix was simply `exec /init.real`.

## Pseudo-filesystem contamination is NOT a problem

sysfs/proc/devpts pre-mounted by a wrapper do not break Android init's own mounts
(tested exhaustively in v9). sysfs shares a global superblock but remounting it
is fine on this kernel.

## Kernel requirements proven

- erofs built-in, NVMe + apple_pcie built-in, loop device (`CONFIG_BLK_DEV_LOOP=y`)
- `CONFIG_DRM_APPLE=y` — DCP display driver present (untested in practice)
- USB host broken: `dwc3-apple: Failed to get reset control` — open issue
