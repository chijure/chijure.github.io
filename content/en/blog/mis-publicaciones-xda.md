---
title: "Everything I published on XDA: ROMs, kernels and recoveries (2014-2026)"
date: 2026-12-27
description: "Twelve years of development for LG, Huawei and Alcatel phones: what each release shipped, what worked, what did not and where to find it."
slug: my-xda-releases
tags: [android, xda, roms, kernel]
draft: false
---

Between 2014 and 2026 I opened 46 development threads on [XDA](https://xdaforums.com): ROMs, kernels, recoveries, guides and mods. This is the tour, phone by phone, with what each release shipped and what was left open.

## In short

- **2014-2015:** my first kernels (Phoenix), mods for MediaTek and the Carliv recovery for the Huawei Y220.
- **2015-2016:** the LG L1 II era: CyanogenMod 10 and 11, four recoveries, two kernels and the guides to get there.
- **2016-2018:** kernels for the LG G3 Stylus and Alcatel POP C, and three ROMs for *corsica*.
- **2026:** back to old phones, with new device trees and every feature tested on real hardware.

The most viewed is still [CyanogenMod 11 for the L1 II](https://xdaforums.com/t/rom-unofficial-single-dual-cyanogenmod-11-for-l1-ii.3225613/), at about 51,000 views, followed by LineageOS 11 for *corsica* (22,000).

## The 2026 work

### LG L20 D100 (MediaTek MT6572)

- [Root and unlock guide](https://xdaforums.com/t/guide-how-to-root-and-unlock-the-bootloader-lg-l20-d100-mt6572.4815122/): root with PurpleDrake, through LG's backup/restore recovery mode, and a **4-byte** LK patch so unsigned recoveries boot. No data wipe and fully reversible. Firmware V10a only.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-l20-d100.4815123/): on the stock kernel, fitted to the real 240x320 screen. Backup and restore verified by MD5.
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-l20-d100.4815125/): an Android 4.4.4 ROM with calls, SMS, HSPA data, Wi-Fi, Bluetooth, FM radio and hardware GPU. **Beta:** the camera can crash if you shoot before it finishes opening, the lock screen clock sometimes renders broken, and GPS, A2DP and in-call audio are unconfirmed.

The story is in [the root]({{< relref "purpledrake-lg-l20.md" >}}), [the LK patch]({{< relref "lk-d100-hipotesis-refutada.md" >}}) and [LineageOS 11]({{< relref "lineageos-11-lg-l20.md" >}}).

### LG G2 Mini LTE D625 (NVIDIA Tegra 4i)

A G2 Mini that is not a Snapdragon, so nothing from the D620 ports applies.

- [Bootloader unlock](https://xdaforums.com/t/guide-how-to-unlock-the-bootloader-lg-g2-mini-lte-d625-tegra-4i.4805319/): two instructions patched in EBT (three bytes) to skip the signature check, installed with `nvflash` from APX.
- [TWRP 3.1.1-1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-1-for-lg-g2-mini-lte-d625.4805322/): fixes the freeze when backing up `/system` in split archives, the white lines without USB and the data wipe LG requests on the key path.
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-g2-mini-lte-d625.4805323/): the **first custom ROM** for this model, with a 3.4.65 kernel built from the GPL source. GPU performance matches stock (79 FPS vs 78.6). Open: 4G and an outdoor GPS fix; in weak signal, calls can be missed during sleep.

### LG Optimus L3 E400 (Qualcomm MSM7x27A)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-lg-optimus-l3-e400.4806727/): a new device tree that aims to match stock V10c. Stock kernel with **a single instruction** patched so FM radio does not hang. Calls, SMS, data, camera, sensors, deep sleep and USB OTG work. Open: a GPS fix and long standby drain.
- [CyanogenMod 10.1](https://xdaforums.com/t/rom-unofficial-4-2-2-cyanogenmod-10-1-for-lg-optimus-l3-e400.4815408/): Android 4.2.2 on a **3.4 kernel built from source**, with the stock V10c radio. Beta: it registers on the network, dials calls, and camera, Wi-Fi and offline charging work. No Bluetooth audio or FM radio, video at 352x288, and it still needs confirming on a second phone.
- [TWRP 3.1.1-0.3](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-3-for-lg-optimus-l3-e400.4806725/): the recovery used to install both ROMs.

Background: [USB OTG without an ID pin]({{< relref "usb-otg-e400.md" >}}), [mobile data]({{< relref "datos-moviles-e400-ril.md" >}}), [the 3.4 kernel]({{< relref "kernel-34-lg-l3.md" >}}) and [the CM10.1 radio]({{< relref "cm101-radio-lg-l3.md" >}}).

### LG Optimus Pro C660 (MSM7227T, with keyboard)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-lg-optimus-pro-c660.4808154/): rebuilt 2.6.35 kernel. QWERTY keyboard without ghost keys, 2048x1536 camera, FM radio, HSDPA data and Wi-Fi hotspot. **Beta**, tested on one unit: MMS does not work, the speaker was silent on mine (probably hardware) and the clock must be set by hand without NITZ.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-optimus-pro-c660.4808153/): the challenge was size. The recovery partition is only **5 MB**, so it runs on a trimmed 2.6.35 kernel.

Related: [TWRP in 5 MB]({{< relref "twrp-5mb-c660.md" >}}) and [USB OTG on the C660]({{< relref "usb-otg-c660.md" >}}).

### Huawei Y220-U05 (MediaTek MT6572, NAND)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-huawei-y220-u05.4805983/): 3.4.5 kernel built from source with the stock components. Calls, SMS, A2DP, FM radio, hardware video and USB tethering. No Bluetooth hands-free.
- [CyanogenMod 10.1](https://xdaforums.com/t/rom-unofficial-4-2-2-cyanogenmod-10-1-for-huawei-y220-u05.4806135/): instead of forcing Gingerbread blobs, it uses the 4.2.2 userspace of another Huawei with the same chip, the Y330-U01. **No framework patches.** Calls (also over a Bluetooth headset), data, Wi-Fi, camera and video work. No FM radio; video is decoded in software.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-huawei-y220-u05.4805984/): with UBIFS support; restoring system, data, cache and boot takes 48 seconds.

More in [TWRP first]({{< relref "y220-twrp-primero.md" >}}) and [the Y220 kernel]({{< relref "kernel-y220.md" >}}).

### Huawei Y210

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-cyanogenmod-7-for-huawei-y210.4792457/): **stable**. Adreno 200 acceleration, frame posting down from 29.5 ms to 3 ms, and a kernel fix so Wi-Fi survives sleep, which fails on stock. No HD video: this hardware has no 640x480 encoder.
- TWRP 3.1.1 ([June thread](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-for-huawei-y210.4792355/) and [April thread](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-for-huawei-y210.4784445/)): for the Y210-0010 and Y210-2010.

### LG E450g

- [LK patch for unsigned recoveries](https://xdaforums.com/t/dev-lg-e450g-lk-uboot-patch-to-boot-unsigned-recovery-images.4791303/), on MediaTek MT6575.

## The LG L1 II era (2015-2016)

The phone with the longest run, from rooting it to Android 4.4.

**Guides:** [root with Framaroot](https://xdaforums.com/t/guide-how-to-root-lg-l1-ii-e410-11-15.3240380/), [bootloader unlock](https://xdaforums.com/t/guide-how-to-unlocking-the-bootloader-lg-l1-ii-e410-11-15.3240392/) and [installing from recovery](https://xdaforums.com/t/guide-how-to-install-in-recovery-lg-l1-ii-e410-11-15.3240400/).

**Recoveries:** [CWM 6.0.5.1](https://xdaforums.com/t/recovery-cwm-6-0-5-1-for-lg-l1ii.3225607/) and its [touch version](https://xdaforums.com/t/recovery-cwm-6-0-5-1-touch-for-lg-l1ii.3240413/), built from the CyanogenMod 11 source; [PhilZ Touch](https://xdaforums.com/t/recovery-l1ii-cwm-advanced-edition-philz-touch.3240411/) and [TWRP 2.8.0.1](https://xdaforums.com/t/recovery-twrp-2-8-0-1-for-lg-l1ii.3296365/).

**ROMs:**

- [CyanogenMod 11](https://xdaforums.com/t/rom-unofficial-single-dual-cyanogenmod-11-for-l1-ii.3225613/) (Android 4.4.4): phone, SMS, Wi-Fi and GPS worked; camera, hardware video and Bluetooth did not.
- [CyanogenMod 10 beta 2](https://xdaforums.com/t/rom-unofficial-cyanogenmod-10-for-l1-ii-beta2.3381649/): the other way round, with camera, Bluetooth, sensors and hardware video, but **no GSM** or FM radio. With PecanCM, Caio99BR and ensarman.
- [CM10 Door ROM](https://xdaforums.com/t/l1-ii-rom-port-jzo54k-4-1-2-cm10-door-rom-build-5-2.3455808/): a port of Jonas Cardoso's original ROM, with phone and camera.

**Phoenix kernels:** [version 01](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-01-kernel-phoenix.3127543/) and [07](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-07-phoenix-2015-07-23.3128510/), Linux 3.4.13 from the LG v10g source, built with SaberMod GCC 4.7: 1.4 GHz overclock, zRAM, F2FS, exFAT, NEON and several I/O schedulers.

**Extras:** [KitKat](https://xdaforums.com/t/lg-l1-ii-lg-l3-ii-logo-kitkat-lg.3225633/) and [Lollipop](https://xdaforums.com/t/lg-l1-ii-lg-l3-ii-logo-lollipop-lg.3225631/) boot logos, and [screenshot templates](https://xdaforums.com/t/lg-lx-series-templates-for-your-screenshots.3384476/) for the Lx series.

## The Phoenix kernel family

| Phone | Base | Highlights |
| --- | --- | --- |
| [LG Optimus Me P350](https://xdaforums.com/t/kernel-phoenix-rc1.2944058/) (2014) | 2.6.32.9 | 1.2 GHz overclock, undervolt, swap |
| [LG L3 E400](https://xdaforums.com/t/l3-kernel-2-3-6-4-0-4-ver-01-phoenix-2015-07-27.3166168/) (2015) | 2.6.38.6 | 1.2 GHz OC, fast charge, zRAM, KSM |
| [LG L1 II](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-07-phoenix-2015-07-23.3128510/) (2015) | 3.4.13 | CPU and GPU OC, F2FS, exFAT |
| [LG L7 II](https://xdaforums.com/t/l7-ii-kernel-4-1-2-ver-02-phoenix-2015-08-10.3155106/) (2015) | 3.4.0 | Intelliplug, KSM, over ten governors |
| [LG G3 Stylus](https://xdaforums.com/t/kernel-lp-3-10-84-lg-optimus-g3-stylus-mt6582-phoenix-v2.3501509/) (2016) | 3.10.84 | MT6582, sound control, F2FS; D693 and D693n |
| [Alcatel POP C1/C2/C3](https://xdaforums.com/t/kernel-3-4-5-alcatel-pop-c1-c2-c3-phoenix-kernel-v1.3538270/) (2017) | 3.4.5 | 1.4 GHz OC, wake gestures, Mali tuning |

The [Linux 3.4.107 kernel for CM12/12.1](https://xdaforums.com/t/kernel-3-4-107-phoenix-v1-cm12-12-1-aosp.3176225/) (2015) completes the series.

## Other releases

- **LG L3:** [Aroma Installer](https://xdaforums.com/t/l3-e400-aroma-installer.3123094/), built from source.
- **Huawei Y220:** [Carliv Touch Recovery 2.1](https://xdaforums.com/t/recovery-carliv-touch-recovery-v2-1-for-huawei-ascend-y220.2890448/) (2014), built on the stock kernel.
- **corsica (2018):** [LineageOS 11](https://xdaforums.com/t/rom-unofficial-single-dual-lineageos-11-for-corsica.3760745/), [LineageOS 12.1](https://xdaforums.com/t/rom-unofficial-single-dual-lineageos-12-1-for-corsica.3777639/) and [PAC-ROM 4.4.4](https://xdaforums.com/t/rom-unofficial-kitkat-4-4-4-corsica-pac-rom-4-4-4-rc-1.3767209/).
- **MediaTek (2014):** [SCSR-Script](https://xdaforums.com/t/mod-tweak-scripts-scsr-script-optimizing-mediatek-devices-2-3.2901737/) and [Media Blass Tuner](https://xdaforums.com/t/mod-media-blass-tuner-tek-for-mediatek-devices.2916213/).

## A warning

Download links in the old threads may be dead. Before flashing anything, check the exact model and make a backup.
