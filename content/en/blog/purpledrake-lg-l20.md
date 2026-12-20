---
title: "A 2014 G3 exploit still opens phones: rooting the LG L20"
date: 2026-12-19
description: "PurpleDrake, the exploit that rooted the LG G3 back in 2014 by abusing a low-level recovery mode, had already worked on the L50 (D213). Today it worked the same way, unchanged, on the L20 (D100)."
tags: [android, root, mediatek, mt6572]
draft: false
---

The [LK bootloader patch]({{< relref "parche-lk-mediatek.md" >}}) already verified on the L50 ({{< g "mt6572" "D213" >}}) solves **unlocking**: being able to flash a custom {{< g "recovery" "recovery" >}}. But before that there has to be **root**, and that's where a much older tool comes in: **PurpleDrake**, from 2014, originally written for the LG G3 by iomonster, jcase and autoprime. The same exploit, with not a single line changed, worked today on the **LG L20 (D100)**.

## A recovery mode built for support staff, not for the user

LG's firmware for this generation of phones has an alternate boot mode, invoked with `adb reboot --bnr_recovery` (backup & restore). On entering it, a service called `brd` runs as **root** and waits for someone to push it a tar file over {{< g "adb" "adb" >}} to `/temp/start_restore`, which it extracts as-is. It's essentially a support tool with no authentication at all: anyone with `adb` access can send it whatever file they want.

PurpleDrake abuses this in two steps. First it pushes a tar containing `fakesu`, a binary with the setuid bit set, which grants temporary root without touching the system at all. Once that temporary root is confirmed, it pushes a second tar — the **permaroot** — that installs `su` and `daemonsu` under `system/xbin` and adds an `install-recovery.sh` to boot. Persistent root, with no reboot in between.

## Why the locked bootloader doesn't get in the way

Unlike the LK patch, this never touches `boot.img` or its signature: all the work happens by writing straight to `/system` using the root that the `--bnr_recovery` mode already grants. Two things about the stock firmware make this work without tripping any boot verification:

- The `fstab` doesn't mount `/system` with `dm-verity`, so modifying it doesn't break any signature chain.
- The stock `init.rc` already defines `service flash_recovery /system/etc/install-recovery.sh`, originally meant so LG could reinstall its own recovery after an update. PurpleDrake reuses that exact hook to launch `daemonsu` on every boot.

## From a 2014 script to three commands

The launcher PurpleDrake ships is an interactive bash wizard, bundling its own 2014-era `adb` for Mac, Windows and Linux. On a modern Ubuntu that old `adb` depends on `libcrypto.so.1.0.0` (OpenSSL 1.0.0), which no longer exists, and it fails silently, stuck forever on "Waiting for device…". The fix, already applied when this was verified on the L50, is to point that call at the system's own `adb`:

```bash
sed -i 's|$ADBPATH/adb|adb|g' assets/purpledrake_main.sh
```

With that out of the way, the whole procedure is three `adb push` calls and a handful of checks:

```bash
adb reboot --bnr_recovery
adb shell "ps | grep brd"                     # confirms the vulnerable mode

adb push start_restore /temp/start_restore
adb push temproot.bin   /temp/start_restore
adb shell "ls -l /temp/fakesu"                # confirms temproot

adb push permaroot.bin /temp/start_restore
adb shell "ls -l /system/xbin/su"             # confirms permaroot

adb reboot
adb shell "su -c id"                          # uid=0(root) gid=0(root)
```

## Same result on two different phones

| Phone | Firmware | `su -c id` | `daemonsu` |
|---|---|---|---|
| LG L50 (D213) | V10c | `uid=0(root)` | 3 processes (`mount:master`, `master`, `0`) |
| LG L20 (D100) | V10a | `uid=0(root)` | 3 processes (`mount:master`, `master`, `0`) |

Zero changes to the exploit between one model and the other: unlike the LK, where every phone has its own compiled binary and its own byte offset to track down, `bnr_recovery` lives in a layer LG seems to have reused unchanged for years, across chip families. The only thing specific to the L20 was confirming the `brd` process was still there.

## What's next

With persistent root in place, the next step is the one that already has a recipe: find the same signature comparison in the D100's LK that got patched on the D213, and confirm whether this firmware's fstab and `init.rc` behave the same as the L50's when it comes to porting TWRP. If the L20 turns out to be as close to the L50 here as it was for the root exploit, it should be the shortest of the three steps.
