---
title: "The PAD703 status bar: copying the factory one in CM7"
date: 2026-12-18
description: "CM7's tablet bar did not convince me. I measured the PAD703's factory-firmware bar and reproduced it with an overlay and a patch of about 30 lines, inert on other devices."
tags: [android, allwinner, a10, cm7, gingerbread, systemui]
slug: pad703-stock-style-status-bar
---

On the **BRONCHO PAD703** ([the port is here]({{< relref "twrp-y-cm7-allwinner-a10.md" >}})) CM7 worked, but I did not like its tablet interface: CM draws a bar with big buttons at the **bottom**. I reflashed the factory firmware to see how the original does it, and decided to copy it in code instead of accepting CM's.

> **Status:** it now runs on the tablet. The bar looks like the factory one in landscape and portrait, and the volume − and + buttons work. What is left is under *Pending*.

## The factory bar, measured

All screenshots come from `fb0`, since Gingerbread has no `screencap`. The bar is a single 38 px strip at the top and is the same in landscape and portrait:

![Factory home screen, landscape](/img/pad703-stock/horizontal-escritorio.png)

![Factory home screen, portrait](/img/pad703-stock/vertical-escritorio.png)

- **Left:** home, the USB icon and the debugging icon.
- **Right:** battery, clock, volume −, volume +, menu and back.
- With the notification panel pulled down, the left side shows the **full date** and the right side does not change.

![Notification panel, portrait](/img/pad703-stock/vertical-notificaciones.png)

Since the firmware is the tablet's own, I pulled its `SystemUI.apk` and decoded it: the layout is a horizontal `LinearLayout` with one 38×38 `ImageButton` per button and 12 dip of margin. It is much simpler than CM's bar.

## How CM7 does it

CM7 replaces AOSP's bar with `CmStatusBarView`. The touch buttons (`status_home`, `status_menu`, `status_back`…) live inside a `buttons` container that the code **moves** left or right depending on a setting, and it **resets their backgrounds** (`_top` or `_bottom`) every time the position changes. So changing the layout is not enough: the code would put its own icons back on top of mine.

## The change

Three pieces, all inside the device tree:

1. **A layout in the overlay** (`overlay/.../SystemUI/res/layout/status_bar.xml`) in the factory order. The CM controls its code expects to find (search, quick notifications, hide, separators) stay in the layout, but inside a hidden container.
2. **The factory icons**, 38×38 with their pressed state, and `status_bar_height` at 38 dip, with the bar on top (`cm_default_bottom_status_bar=false`).
3. **A patch of about 30 lines** in `CmStatusBarView`: two optional volume buttons that inject `KEYCODE_VOLUME_DOWN` and `KEYCODE_VOLUME_UP`, and a `return` before the backgrounds are reset. The "factory mode" turns on **only if the layout defines those two buttons**; on any other device the layout does not have them and the patch does nothing.

That condition is what makes it safe in a shared tree: no other device changes behavior, and the patch installs and uninstalls with the same `apply-patches.sh` as the rest.

## The result on the tablet

CM7 with the overlay, in landscape and portrait. It is the same 38 px strip at the top, with home on the left and wifi, signal, battery, clock, volume −/+, menu and back on the right, and no big bar at the bottom:

![CM7 with the factory bar, landscape](/img/pad703-cm7/horizontal-escritorio.png)

![CM7 with the factory bar, portrait](/img/pad703-cm7/vertical-escritorio.png)

The volume − and + buttons open the volume panel and change the level. Rotation works in landscape and portrait.

## What it took to find out

| Problem | Cause | Way out |
|---|---|---|
| `input swipe` does not exist | Gingerbread's `input` only has `text` and `keyevent` | `sendevent` on the touchscreen, with the screen **on** |
| Portrait captures came out rotated | `fb0` is the physical panel: portrait content arrives rotated 90° | Rotate the PNG 90° on the PC |
| One capture came out all black | The screen had gone off by timeout | `svc power stayon true` while capturing |
| The new firmware did not fit our layout | The official 2.3.4 boots the kernel from `nanda/linux/bImage` and puts `system` on `nandc`; ICS uses `nandc` for `boot` | Back everything up and go back to ICS before flashing anything |

The last row is a warning: the CM7 zip writes `boot.img` to `nandc`, and in the 2.3.4 layout **that is the system**. Flashing it there would have wiped it.

## Pending

- *See whether the bar with the panel pulled down should show the date like the factory one; right now it does not.*
