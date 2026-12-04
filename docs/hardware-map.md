# Hardware map — MacBookAir10,1 (j313 / t8103 / Apple M1)

## Storage layout (NVMe)

macOS and Linux enumerate partitions **identically** (disk0sN = nvme0n1pN):

| Linux | macOS | size | role | fs |
|---|---|---|---|---|
| nvme0n1p1 | disk0s1 | 524MB | Apple APFS ISC | — |
| nvme0n1p2 | disk0s2 | 185GB | macOS APFS container | — |
| nvme0n1p3 | disk0s3 | 2.5GB | APFS (Linux-support stub) | — |
| nvme0n1p4 | disk0s4 | 537MB | **ESP (EFI - AUROR)** — boot files | vfat |
| nvme0n1p5 | disk0s5 | 1.1GB | ALARM boot | — |
| nvme0n1p6 | disk0s6 | 41.9GB | ALARM root (Arch Linux ARM) | btrfs |
| nvme0n1p7 | disk0s7 | 5.4GB | Apple APFS Recovery | — |
| nvme0n1p8 | disk0s8 | 3.7GB | **Android system** — GPT PARTNAME `system` | erofs |
| nvme0n1p9 | disk0s9 | 262MB | **Android vendor** — PARTNAME `vendor` | erofs |
| nvme0n1p10 | disk0s10 | 33.6MB | **metadata** — PARTNAME `metadata`; used as raw log channel | blank |
| nvme0n1p11 | disk0s11 | 10.1GB | **userdata** — PARTNAME `userdata`; blank | blank |

⚠️ This layout predates the native-device redesign — see roadmap doc. The ALARM
Linux partitions (p5/p6) are slated for removal in the clean setup.

## Boot files on ESP (`/Volumes/EFI - AUROR/`)

- `evox/Image` — kernel 7.3.0+ (65MB uncompressed, everything built-in)
- `evox/initramfs.img` — production Android ramdisk
- `evox/initramfs-debug.img` — debug ramdisk (legacy diagnostic series v3–v13)
- `evox/initramfs-fox.img` — **OrangeFox recovery ramdisk** (active development)
- `limine.conf` — boot menu, 5 entries

⚠️ ESP is mounted by the macOS menu-bar EFI utility, not by default macOS
automount. After every reboot: click Mount EFI before file ops.

## Input/output state

| device | state |
|---|---|
| Built-in keyboard (SPI) | ✅ works — evdev |
| Trackpad (SPI) | expected evdev pointer, untested |
| Keyboard backlight | sysfs node exists (`kbd_backlight`) |
| Display panel | kernel console works; full KMS unproven |
| Backlight control | sysfs `apple-dcp-bl` exists |
| USB-C host | ❌ broken in kernel — dwc3 reset control failure |
| WiFi/BT | not yet evaluated |
| Audio (tas5770l/cs42l83) | UCM2 profiles staged, untested |
