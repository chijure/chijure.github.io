---
title: "Porting kernel 3.4 to the LG L3: building the board that did not exist"
date: 2026-12-27
description: "The LG L3 E400 had no Linux 3.4 board. How it was built: first boots, display, WiFi, audio, memory and a reboot every ten minutes."
slug: porting-kernel-34-lg-l3
tags: [android, kernel, e400, qualcomm]
draft: false
---

The **LG Optimus L3 (E400)** shipped with Linux 2.6.38. To take it to CM10.1 I wanted a **3.4** {{< g "kernel" "kernel" >}}, like its L5 and L7 siblings. There was no board for it. This is the story of the port; the modem, sensor and camera problems are in [the November post]({{< relref "kernel-34-lg-l3.md" >}}).

## The phone

| | |
| --- | --- |
| SoC | Qualcomm MSM7225A (board `e0`) |
| RAM | 384 MB; the kernel sees 307 MB |
| Screen | 320x240, Tovis panel over EBI2 |
| Stock kernel | 2.6.38.6 |
| Base of the port | TeamHackLG `lge-kernel-lproj` |

## Picking the branch

I started on the `kk` branch and moved to `jb42`. `kk` only has {{< g "ion" "ION" >}}; `jb42` also has {{< g "pmem" "PMEM" >}}, which is what the CM9 {{< g "gralloc" "gralloc" >}} understood, my test bench to isolate the kernel.

The E400 went in as its own board, `MACH_MSM7X25A_E0`, in the vee3 (L3 II) family. It reuses that board's Bluetooth, camera, storage, WiFi and regulators, and replaces only three files: the machine description, the audio table and the key map. vee3 stays untouched.

## First boots

Before touching the boot partition, the new kernel ran from {{< g "recovery" "recovery" >}}. What had to be fixed:

- **No backlight:** the E400 uses the BU61800 chip, not the RT9396.
- **Charger mode loop:** without `LGE_HANDLE_PANIC` the reset left no reason and the bootloader kept going into charging.
- **Inverted colours:** the L3 II panel init sequence does not work here. I ported the ILITEK one from 2.6.38.
- **Touchscreen at risk:** the driver read the firmware version as 0 and tried to reflash the chip, erase included. Disabled for E0.
- **Button backlight:** on this phone it hangs from the PMIC (MPP3), not the backlight chip.
- **Video memory:** bring PMEM back and keep a single ION heap. With four, the kernel boot-looped.

## The jump to CM10.1

The first ZIP hung on the LG logo: `init.e0.rc` used the `on emmc-fs` trigger, which only exists in CM9's init. With `on fs`, **Android 4.2.2 booted**.

### WiFi

The driver is not built with the kernel: I used the L5's `wlan.ko`. To load it, the kernel had to match its {{< g "vermagic" "vermagic" >}} and symbol CRCs, which meant turning tracing off (it changed the size of `struct module`). Result: 170 of 170 symbols matching. It also needed the L5 firmware.

Joining a network panicked the phone: the driver expects the user pointer in `SIOCSIWPRIV` and the kernel passed `NULL`. One patch in `wext-core.c`.

### Audio

Nothing played because the system loaded the AOSP *stub* HAL, which accepts audio and throws it away. With the real HAL the speaker worked but the headphones did not: my `audio_policy.conf` lost against the generic copy in `full.mk`, because **the first copy rule wins**.

### Memory

With about 300 MB usable, zram helps. The one in this tree depended on x86, so I brought the 2.6.38 driver over and adapted it to 3.4: 80 MB of compressed swap.

### Stuck on the logo

After a forced power-off the phone stayed on the logo. The bootloader asks for charger mode and `init` launched `/charger`, which was not installed: a commented line in `e400.mk` ended in `\` and swallowed the packages after it.

## The reboot every ten minutes

The worst one: a hard reset at **612 seconds**, with no {{< g "panic" "panic" >}}, even when idle.

What narrowed it down was running the **same CM10.1 ramdisk** on both kernels: 2.6.38 lasted 1850 seconds; 3.4 always died. I turned off twelve 3.4-only options, deep idle, WiFi, Bluetooth and the charger. Nothing changed.

It went away after restoring the full stock firmware, with the same kernel. I do not know which piece did it, so I count it as solved, not explained.

## The last one: fifteen seconds of silence

In December the sound recorder produced empty files. The E400 modem does not use the CAD protocol, but with CAD off the `audmgr` driver returned before waking the waiter. Every audio enable ran into a **15-second** timeout. One `wake_up()` fixed it.

## The twelve commits

| Commit | Change |
| --- | --- |
| `6bada0ef` | E400 (`e0`) board |
| `0353e625` | Touch, lights and panel in the shared drivers |
| `65a82c34` | `audmgr`: skip the CAD protocol |
| `bc20b684` | zram on ARM |
| `2fa73316` | `cyanogenmod_e0_defconfig` |
| `12666c3d` | Wireless extensions patch |
| `deb2e61d` | USB mass storage for OTG |
| `161cf74c` | Two touch keys: menu and back |
| `096f741b` | RPC server the GPS asks for |
| `a36decf9` | Sensor I2C pins |
| `0747637e` | Proximity sensor power |
| `74c887be` | `audmgr`: wake the waiter |

## Code

- [Kernel, `android-msm-3.4-jb4.2-e0` branch](https://github.com/chijure-android-system-development/lge-kernel-lproj/tree/android-msm-3.4-jb4.2-e0)
- [Device tree, `cm-10.1` branch](https://github.com/chijure-android-system-development/android_device_lge_e400/tree/cm-10.1)

Thanks to TeamHackLG, whose L-series kernel and trees were the base for all of it.
