---
title: "CM10.1 on the LG L3: getting a Gingerbread radio to dial"
date: 2026-12-27
description: "CM10.1 now works on the LG L3 E400g. The radio needed Gingerbread blobs and a binary patch for a crash on dialling."
slug: cm101-radio-lg-l3
tags: [android, ril, e400, qualcomm]
draft: false
---

CM10.1 (Android 4.2.2) on the [3.4 kernel]({{< relref "kernel-34-lg-l3.md" >}}) is now usable on an **LG L3 E400g**. The radio was still untested. The modem only has {{< g "gingerbread" "Gingerbread" >}} firmware, so its blobs had to live with Jelly Bean.

## Before the radio

- **The sound recorder did not work:** the kernel `audmgr` driver never woke the waiter when CAD is not used.
- **Internal storage and microSD were misdetected:** fixed with `vold.fstab` and `storage_list`.

## Bringing up the radio

- `qmuxd`, `netmgrd` and 22 libraries from the stock V10c ROM.
- `libril-qc-1.so` wants ICU 4.4 symbols (`_44`) and Jelly Bean ships ICU 48: seven of them were renamed in the binary.
- The services were in `class late_start`, which never starts on this phone. They moved to `main`.
- `apversion` expected an identifier starting with `LGP`; this modem answers `LGE400g`.

Result: SIM ready, signal and registration on Movistar Peru with HSDPA.

## `rild` died on dialling

Registration worked, but every call ended in a `SIGSEGV` inside `qcril_cm_callsvc_request_dial`.

My first guess was a missing field: CM7 sends an extra integer in `dial()` and CM10.1 does not. Patching the jar changed nothing, and disassembling `libril.so` showed why: it never reads that integer.

The bug sat between the two blobs. `libril` puts the `uusInfo` pointer of `RIL_Dial` at offset 8, and `libril-qc-1` reads it at 12, where there is only stack garbage. The fix changes five instructions:

```
ldr r3, [r3, #12]   ->   ldr r3, [r3, #8]     (db 68 -> 9b 68)
```

After that the outgoing call reached ringing.

## Status

The radio is **not in the ROM yet**: I tested it by mounting the files over `/system`. Call audio (the SIM had no balance), incoming calls, SMS and mobile data are still to be confirmed.

## Code

- [Device tree](https://github.com/chijure-android-system-development/android_device_lge_e400/tree/cm-10.1)
- [3.4 kernel](https://github.com/chijure-android-system-development/lge-kernel-lproj/tree/android-msm-3.4-jb4.2-e0)
- [Blobs](https://github.com/chijure-android-system-development/android_vendor_lge_e400/tree/cm-10.1) (radio changes not included yet)
