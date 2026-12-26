# device_xiaomi_redwood-kernel-7.3

A ready-to-use **Linux 7.3** kernel for the **Redmi Note 12 Pro 5G / POCO
X5 Pro 5G** (`redwood`, SM7325), for building a ROM. Nothing here has to be
compiled: the ROM build just copies these files in.

The kernel is Android Common Kernel `android18-7.3` with `android18-7.3-lts` and
Linux stable 7.3.11 merged in (`7.3.11-android18-Suvkernel`), with Qualcomm's lahaina platform
carried over from the 6.18 kernel. It is built from the `main` branch of
[redwood-7.3-kernel](https://github.com/xiaomi-sm7325-devs/redwood-7.3-kernel), with
the vendor modules from
[redwood-7.3-modules](https://github.com/xiaomi-sm7325-devs/redwood-7.3-modules).
`build-info.txt` says exactly which build this is.

Two branches: `main` has KowSU built in (the `ksu` build), and
`noroot` is the same kernel without root. What works is tracked in
[redwood-7.3-devicetrees](https://github.com/xiaomi-sm7325-devs/redwood-7.3-devicetrees#status).

The 7.3 kernel is in stable beta. The stable kernel is
[device_xiaomi_redwood-kernel-6.18](https://github.com/xiaomi-sm7325-devs/device_xiaomi_redwood-kernel-6.18).

## What's inside

| File | What it is |
|---|---|
| `Image` | The kernel, with KowSU built in |
| `dtb/` | The SoC device tree, the same one the 6.18 prebuilt ships |
| `dtbo.img` | redwood's own hardware description, laid over the SoC one |
| `vendor_ramdisk/` | Every kernel module, plus `modules.load`, the order they load in |
| `kernel-headers/` | The 5.4 kernel headers. On purpose: the phone's vendor userspace was built against them. `display/` comes from the 7.3 display driver instead, for the sm8450 display HAL |
| `build-info.txt` | Kernel version, build number, commits and module count |

## How to use it

It drops into a tree set up for the 6.18 prebuilt: point `KERNEL_PATH` here
instead.

```make
KERNEL_PATH := device/xiaomi/redwood-kernel-7.3
TARGET_PREBUILT_KERNEL := $(KERNEL_PATH)/Image
TARGET_BOARD_KERNEL_HEADERS := $(KERNEL_PATH)/kernel-headers
BOARD_PREBUILT_DTBOIMAGE := $(KERNEL_PATH)/dtbo.img
BOARD_PREBUILT_DTBIMAGE_DIR := $(KERNEL_PATH)/dtb
BOARD_VENDOR_RAMDISK_KERNEL_MODULES := $(wildcard $(KERNEL_PATH)/vendor_ramdisk/*.ko)
BOARD_VENDOR_RAMDISK_KERNEL_MODULES_LOAD := $(strip $(shell cat $(KERNEL_PATH)/vendor_ramdisk/modules.load))
BOARD_KERNEL_CMDLINE += binder.impl=rust iommu.strict=1
```

- `binder.impl=rust`: the Rust Binder module is in `modules.load`.
- `iommu.strict=1`: the SMMU flushes its TLB on every unmap.
- The netlink fallback for vendor SELinux policy that 6.18 needed
  `redwood.nlmsg_legacy` for is on by default in 7.3.

## Before you flash

- Back up your data first.
- Don't mix it with a 6.18, 6.12 or 5.4 boot or vendor_boot image: the
  modules only load on this exact kernel build.
- PixelOS 17.2 (QPR2) is the tested ROM.

## License

The kernel and its modules are GPL-2.0. Their source is in the repositories
linked above.
