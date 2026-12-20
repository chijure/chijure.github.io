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

## What's still open

The exact spot where `RECOVERY` gets verified is still unlocated. The most promising lead: keep tracing inside the partition open/read functions until finding where they hand off to the secure-boot module, instead of assuming — as I did the first time — that no visible call means no verification.
