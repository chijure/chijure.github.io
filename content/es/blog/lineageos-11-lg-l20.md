---
title: "LineageOS 11 en el LG L20: de un teléfono bloqueado a tres hilos en XDA"
date: 2026-12-26
description: "El LG L20 (D100) ya tiene root, bootloader parchado, TWRP y LineageOS 11 publicados. Lo que costó que arrancara, sonara y tomara fotos."
tags: [android, mediatek, mt6572, lineageos]
draft: false
---

El **LG L20 (D100)** ya tiene todo publicado: root y desbloqueo, {{< g "twrp" "TWRP" >}} 3.1.1 y LineageOS 11 (Android 4.4.4). Las entradas anteriores contaron el [root]({{< relref "purpledrake-lg-l20.md" >}}) y el [parche al LK]({{< relref "lk-d100-hipotesis-refutada.md" >}}). Faltaba la ROM.

## Lo que hubo que arreglar

- **No arrancaba:** `init` no podía cargar la política SELinux de este kernel KitKat. Se resolvió con `androidboot.selinux=permissive` en la línea de comandos.
- **Teléfono y mensajes se caían:** al `BOOTCLASSPATH` le faltaban jars de telefonía. La causa era un `init.environ.rc` viejo, sobrante de cuando el árbol solo compilaba el recovery.
- **Cámara en negro:** el HAL de MediaTek necesita una ventana de `SurfaceView`; la app Camera2 le daba una `TextureView`.
- **El obturador se quedaba quieto:** el HAL entrega el JPEG en un mensaje propio de MediaTek que hay que desempaquetar en `CameraClient`.
- **Micrófono mudo:** `make` no recompila cuando solo cambian los CFLAGS, así que `libaudioflinger` seguía sin el ajuste.
- **Radio FM:** app nueva sobre el driver de MediaTek, con un cambio en el HAL de audio para que suene también por el altavoz.

## Estado

Es una **beta**. Siguen pendientes un cierre de la cámara si se dispara antes de que termine de abrir, dígitos del reloj de bloqueo que a veces salen rotos, y confirmar el GPS. El audio en llamada por auricular y Bluetooth A2DP no está probado.

## Descargas y código

- [Guía de root y bootloader](https://xdaforums.com/t/guide-how-to-root-and-unlock-the-bootloader-lg-l20-d100-mt6572.4815122/)
- [TWRP 3.1.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-l20-d100.4815123/)
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-l20-d100.4815125/)
- Código: [dispositivo](https://github.com/chijure-android-system-development/android_device_lge_luv20ss/tree/cm-11.0), [árbol común MT6572](https://github.com/chijure-android-system-development/android_device_lge_mt6572-common) y [blobs](https://github.com/chijure-android-system-development/android_vendor_lge_luv20ss)
