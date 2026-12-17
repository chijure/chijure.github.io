---
title: "TWRP on a 5 MB partition: the LG C660"
date: 2026-11-02
description: "The C660's recovery partition is 5 MB. Here is how TWRP 3.1.1 ended up at 4.35 MB, with adb, sideload and USB storage."
tags: [android, twrp, kernel]
draft: false
---

The `recovery` partition of the **LG Optimus Pro C660** is an {{< g "mtd" "MTD" >}} of just `0x500000` bytes (5 MB). With the stock {{< g "recovery" "recovery" >}} {{< g "kernel" "kernel" >}} (3.2 MB), {{< g "twrp" "TWRP" >}} does not fit, so the kernel had to be slimmed down.

## The result

The final image is **4,349,952 bytes**, with about 0.9 MB free. The touchscreen, {{< g "adb" "adb" >}}, `adb sideload`, USB storage for the microSD, and writing the image with `flash_image` and reading it back identical all work. {{< g "mtp" "MTP" >}} and internal storage are left out, because the phone has none.

## What it took to find out

| Symptom | Cause | Fix |
|---|---|---|
| adb does not show up | KitKat's `adbd` expects {{< g "functionfs" "FunctionFS" >}} and this kernel uses the old `/dev/android_adb` | Include the {{< g "gingerbread" "Gingerbread" >}} `adbd` |
| adb still does not show up | Gingerbread's `adbd` exits if it cannot open its TCP listener | `CONFIG_INET=y` in the kernel |
| "Reboot to system" goes back to recovery | LG's {{< g "bootloader" "bootloader" >}} leaves a mark in `misc` and TWRP cannot write the {{< g "bcb" "BCB" >}} on MTD | An `init` service that wipes `misc` at boot |
| The screen keeps an old image | The LCD only refreshes with `FBIOPAN_DISPLAY` | `TW_FBIOPAN := true` |
| `adb sideload` fails | TWRP serves the zip through {{< g "fuse" "FUSE" >}} and the kernel had it off | `CONFIG_FUSE_FS=y` (+25 KB) |

## An Android 4.4 detail

KitKat's build system does not detect changes in `LOCAL_CFLAGS`. If you change a flag and the image comes out identical, delete the intermediates of `libminuitwrp` and `recovery` and check that the md5 changes.
