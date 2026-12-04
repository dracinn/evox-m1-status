# Roadmap — the native Android device vision

Goal: install and boot flow indistinguishable from a phone, adapted to Apple boot constraints.

## Target architecture

```
power on → Apple boot ROM → m1n1 → u-boot → Android boot.img → Android
                                    ↓ (fastboot mode on demand)
                              fastboot over USB-C
```

| phone concept | Apple Silicon analog |
|---|---|
| boot ROM / xbl | Apple boot ROM + m1n1 (fixed, immutable) |
| fastboot bootloader (aboot) | **u-boot** — speaks fastboot over USB-C natively, boots Android boot.img |
| boot partition | GPT `boot` — standard boot.img |
| recovery partition | GPT `recovery` — OrangeFox image |
| system/vendor/userdata/metadata | already correct naming, relayout cleanly |
| install flow | boot OrangeFox → format → flash zip OR fastboot flash |

## Key decisions taken

- **fastboot over USB-C is in scope** (user decision 2026-12-03) — developer install path.
  u-boot's gadget mode runs pre-kernel, so the broken in-kernel USB host driver does
  NOT block fastboot. Open research item: dwc3 peripheral-mode support in asahi u-boot.
- **No Linux distro anywhere in the boot path** — ALARM/limine/grub scaffolding gets
  removed entirely. u-boot may remain as the bootloader proper (it's small and
  phone-analogous); limine/grub do not.
- EvoX build reconfigured to produce **standard artifacts**: boot.img, recovery.img,
  system.img, vendor.img — install = flash standard images, all Android tooling
  knowledge transfers.

## Workstreams

1. **OrangeFox recovery bring-up** (active) — see recovery-bringup.md
2. **u-boot fastboot configuration** — dwc3 peripheral mode, fastbootd integration
3. **Clean GPT layout design** — boot/recovery partitions, sizes, misc needed?
4. **EvoX boot.img packaging** — BoardConfig rework for standard image generation
5. **Installer flow** — OrangeFox zip that formats+flashes everything (bootchain-flash
   script already exists in device tree for ESP payloads)
6. **macOS coexistence** — boot-picker entries, 1TR flow, preserving macOS install
