---
title: "LineageOS 11 on the LG L20: from a locked phone to three XDA threads"
date: 2026-12-26
description: "The LG L20 (D100) now has root, a patched bootloader, TWRP and LineageOS 11 published. What it took to make it boot, make sound and take photos."
slug: lineageos-11-lg-l20
tags: [android, mediatek, mt6572, lineageos]
draft: false
---

Everything for the **LG L20 (D100)** is now published: root and unlock, {{< g "twrp" "TWRP" >}} 3.1.1 and LineageOS 11 (Android 4.4.4). Earlier posts covered [root]({{< relref "purpledrake-lg-l20.md" >}}) and the [LK patch]({{< relref "lk-d100-hipotesis-refutada.md" >}}). The ROM was what remained.

## What needed fixing

- **It didn't boot:** `init` could not load the SELinux policy on this KitKat kernel. Solved with `androidboot.selinux=permissive` on the command line.
- **Phone and messaging crashed:** telephony jars were missing from `BOOTCLASSPATH`. The cause was a stale `init.environ.rc` left over from when the tree only built the recovery.
- **Black camera preview:** the MediaTek HAL needs a `SurfaceView` window; the Camera2 app was giving it a `TextureView`.
- **Dead shutter button:** the HAL delivers the JPEG in a MediaTek-specific message that has to be unwrapped in `CameraClient`.
- **Silent microphone:** `make` does not rebuild when only CFLAGS change, so `libaudioflinger` still lacked the fix.
- **FM radio:** a new app on the MediaTek driver, plus an audio HAL change so it also plays on the speaker.

## Status

It is a **beta**. Still pending: a camera crash if you shoot before it finishes opening, lockscreen clock digits that sometimes render broken, and confirming GPS. In-call audio through earpiece and Bluetooth A2DP are untested.

## Downloads and source

- [Root and bootloader guide](https://xdaforums.com/t/guide-how-to-root-and-unlock-the-bootloader-lg-l20-d100-mt6572.4815122/)
- [TWRP 3.1.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-l20-d100.4815123/)
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-l20-d100.4815125/)
- Source: [device](https://github.com/chijure-android-system-development/android_device_lge_luv20ss/tree/cm-11.0), [MT6572 common tree](https://github.com/chijure-android-system-development/android_device_lge_mt6572-common) and [blobs](https://github.com/chijure-android-system-development/android_vendor_lge_luv20ss)
