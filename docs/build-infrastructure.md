# Build infrastructure

## Cloud VM (OVH)

- Instance `evox-build`: c3-64 — 32 vCPU / 64GB / 400GB, US-EAST-VA-1
- Bring up: `cd evox-build-infra && bash tools/cloud/up.sh` (config in tools/cloud/config.env)
- Tear down: `bash tools/cloud/down.sh` — **hourly billing, don't leave running idle**
- SSH: `ssh -i ~/.ssh/evox-cloud_ed25519 ubuntu@<ip>`
- Storage is ephemeral — rsync artifacts out before teardown

## Pipelines

**EvoX Android 17** (`tools/build/in-vm-build.sh`): sync pinned manifest → stage Mesa
prebuilts → stage kernel prebuilts → breakfast + m → dist artifacts.

**OrangeFox** (ad-hoc, `/tmp/fox-build.sh` on VM — should be promoted into the infra repo):
sync fox_16.0 → stage device tree to `device/apple/m1` → apply fox-specific patches
(armv8-2a downgrade, portrait theme) → `lunch twrp_j313-bp2a-userdebug` → `mka recoveryimage`
→ artifact at `out/target/product/j313/OrangeFox-R12.0-Unofficial-j313.img`.

## Kernel

Built by evox-kernel-apple-m1 scripts from pinned aurora-silicon/linux commit.
Merged config: android16-base + apple_m1 fragment → 7.3.0+ fat Image (~65MB,
everything built-in, no modules/compression). Deployed to ESP manually at present.

## Artifact flow (current)

```
cloud VM build → scp to Mac → extract/repack as needed → copy to ESP → boot test
```
This manual loop is temporary — the native-device plan replaces it with
fastboot flash and OrangeFox zip install.
