---
title: "Static analysis said there was no signature check. A hardware test said otherwise"
date: 2026-12-19
description: "I traced the LG L20 (D100) LK bootloader with radare2 and concluded recovery wasn't signature-checked. A one-byte hardware test proved it was — and showed why it pays to test before trusting the disassembly."
tags: [android, bootloader, mediatek, mt6572]
draft: false
---

After [patching the L50's LK]({{< relref "parche-lk-mediatek.md" >}}), the **LG L20 (D100)** looked like the obvious next candidate for the same recipe: same {{< g "mt6572" "MT6572" >}} SoC, the same `"Boot Certificate Cannot Be Verified!!!"` string in the binary, even the same `muse72_s5_kk` board already documented in the D213's kernel source. I diffed the two {{< g "lk" "LK" >}} binaries byte for byte: **256,122 of 524,288 bytes differ**. Not the same build — each board was compiled separately — so there was no shortcut this time: it had to be disassembled from scratch.

## Finding the entry point without knowing the load address

The first thing missing from a symbol-less LK is the address it runs at in RAM. I found it without guessing: the binary itself carries a self-relocation routine near the start — it compares its current runtime address against the address it was linked for, and copies itself if they don't match. That comparison uses an embedded value (`link_base = 0x80020000`) that is exactly the real load address. Confirmation came for free: the size of that copy matched, byte for byte, the `size` field in the file's own header. Two independent calculations landing on the same number is not a coincidence.

## One dispatcher, three partitions, many branches

Using `radare2`, I located the central dispatcher: a 1,454-instruction function that decides, based on a numeric mode, whether to load `BOOTIMG`, `RECOVERY`, or `FACTORY`. I followed the `BOOTIMG` path to the end and found exactly the expected pattern: open the partition, read it, call a verify function, and if the result is non-zero, print `"Boot Certificate Cannot Be Verified!!!"` and return an error. That's the real gatekeeper.

I followed the `RECOVERY` path with the same care — and found nothing like it. It opens the partition, reads it, checks a couple of I/O error flags, and ends with a **profiling** message (`"load recovery.img takes %d ms"`), not an error. No call to the verify function anywhere along the way.

Conclusion, at that point: **recovery isn't signed on this build.** If true, no LK patch would be needed at all — a custom recovery could just be flashed directly.

## The test that disproved it

Before trusting that conclusion, I tested it the cheapest way possible: took a copy of the stock recovery (not the original, already backed up with its SHA256), flipped **a single byte** inside the real kernel — not the header, not the padding — flashed it, and rebooted into recovery.

Certificate error screen. The hypothesis was wrong.

The most likely explanation: `RECOVERY`'s verification doesn't live in the dispatcher I traced — it probably happens inside the partition open/read functions I called but never fully opened up (`fcn.800223cc`, `fcn.800228c8`), or in a lower-level module (`sec_boot.c`, which shows up in the binary's own embedded strings, but whose cross-references the automatic analyzer couldn't resolve). The static trace ran out exactly at a point where there was no way to know without testing.

## Why the test was safe to run

The whole experiment touched a single partition (`/dev/recovery`), never the bootloader (`/dev/uboot`). Normal Android boot, which depends only on the LK and `BOOTIMG`, was never at risk — and that held: the phone got stuck on the certificate-error screen when entering recovery, but a normal reboot brought it straight back to Android. With the stock recovery restored from backup and its SHA256 verified byte for byte, the experiment left no permanent change behind.

## Round two: a fuller trace, same result

I went back to the lead the first pass left open, with more patience this time: instead of stopping at the dispatcher, I traced instruction by instruction the open/read functions `RECOVERY` actually calls. I found something the first pass missed — several of those functions call others not by a fixed address (`bl`), but through a function pointer stored in a struct (`blx r1`), resolved at runtime. That's exactly the kind of call a standard cross-reference search doesn't catch, and it explains why the first search came back clean.

I followed that indirection all the way through: it turned out to be a generic block-I/O reader, no cryptography involved, with a default value pulled from a shared pointer table — the same default other, unsigned partitions use. I also confirmed, with a direct binary search for the `BOOTIMG` verify function's address across the entire file, that it never appears as data anywhere else in the binary — meaning it's never stored as a pointer to be called from somewhere else. It's a fully isolated path.

I also found, in a region of the binary the automatic analysis had never touched, strings mentioning "verify signature" and a partition named `SECRO`. It looked like the decisive find — until I looked at the raw bytes: not a cryptographic routine at all, just a standard CRC32 table (recognizable by its first value, `0x77073096`, the one any IEEE 802.3 CRC-32 table starts with). And in MediaTek's own vocabulary, `SECRO` usually refers to verifying the modem/radio firmware, not recovery. Lead discarded.

## What's still open

The exact spot where `RECOVERY` gets verified is still unlocated, despite a much more thorough trace than the first attempt. What did get more solid: the `BOOTIMG` verify chain is now confirmed end to end as fully isolated, and two reasonable leads (the function-pointer indirection, and the `SECRO` region) were ruled out with evidence, not assumption. Manual linear disassembly is now hitting diminishing returns — parts of the binary don't even decode reliably without a disassembler that follows real execution flow. The next step with better odds isn't reading more bytes; it's tracing the boot live.

## Round three: Ghidra, a test that confused me, and the patch that actually worked

I installed Ghidra (headless, with a portable JDK 21 since the system only had Java 8) and fed it the ~950 function addresses `radare2` had already found, so it would disassemble them as Thumb before running its own analysis. The difference was immediate: where I used to reconstruct control flow by hand, one instruction at a time, I now had clean C pseudocode for every function.

That resolved something the linear disassembly had been quietly getting wrong: two *adjacent* code blocks in the dispatcher, which I had read as one continuous sequence, were actually two separate branches of the same mode `switch` — one for `mode == 2` (tied to `bnr_recovery`, which validates the `RECOVERY` partition with no cryptography) and one for `mode == 200` (which validates `BOOTIMG` twice, also with no cryptography). Neither calls the real verification function — that one is only invoked for modes `{0, 2, 3, 7}`, and always against the `BOOTIMG` partition, never `RECOVERY` directly.

With that clarity, I finally ran the test I'd been putting off: I built a recovery of my own (more on that below) and flashed it without touching the bootloader. The result contradicted the reading I had just made: even though `BOOTIMG` was never touched, the exact string I already knew, `"ERROR : Boot Certification Verification"`, showed up. `BOOTIMG`'s cryptographic check fired because of a change that only touched `RECOVERY`. The simplest explanation is that the check doesn't cover just `BOOTIMG`'s raw bytes — it covers a combined hash that also depends on `RECOVERY`'s content, a chain-of-trust design that's not unusual in carrier firmware, built precisely so that replacing one partition alone isn't enough.

## A fast recovery path, just in case

Before risking anything on the bootloader I needed a way to recover it that didn't depend on Android or the LK booting. I found it in `mtkclient` (the open-source tool that speaks MediaTek's BootROM/Preloader protocol): with the phone fully powered off and connected while holding Vol-down, it drops into download mode even with the LK completely hung, and lets you read or write any partition in seconds. I had to manually add the VID/PID that LG's own diagnostic mode uses (`1004:61f1`, not MediaTek's generic one) to its known-device table, but once that was done, restoring `/dev/recovery` from the verified backup took under five seconds. That same path stayed ready as the safety net for the bootloader.

## The patch

With that safety net in place, I located the exact function that makes the cryptographic call (`FUN_8003f0e0`, a 32-instruction wrapper) and replaced it with two instructions: `movs r0, 0; bx lr` — unconditional success, nothing else in the binary touched. Four bytes changed out of 524,288.

The result: normal Android boot, unchanged. And flashing the custom recovery and rebooting into it: **the certification error no longer appeared**, `adb` detected the device running the compiled recovery (`ro.build.display.id` matched the build exactly), with root access. The screen stays black — still to debug, likely a framebuffer/panel issue, not a boot failure — but the block that started this whole project is gone.

## What's next

What booted today isn't TWRP yet: it's CyanogenMod 11's own recovery (ClockworkMod-style), built from a full CM11 tree because the `twrp-4.4` tree I had prepared turned out to be an unsynced skeleton. The next step is syncing the real TWRP minimal manifest (there's a dedicated Docker environment for that) and chasing down the black screen.
