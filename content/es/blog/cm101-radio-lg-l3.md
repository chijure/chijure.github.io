---
title: "CM10.1 en el LG L3: hacer marcar a una radio de Gingerbread"
date: 2026-12-27
description: "CM10.1 ya funciona en el LG L3 E400g. Para la radio hubo que usar blobs de Gingerbread y parchar en binario un cuelgue al marcar."
tags: [android, ril, e400, qualcomm]
draft: false
---

CM10.1 (Android 4.2.2) con [kernel 3.4]({{< relref "kernel-34-lg-l3.md" >}}) ya es usable en un **LG L3 E400g**. Faltaba la radio, que seguía sin probar. El módem solo tiene firmware de {{< g "gingerbread" "Gingerbread" >}}, así que hubo que hacer convivir sus blobs con Jelly Bean.

## Antes de la radio

- **La grabadora de voz no funcionaba:** el driver `audmgr` del kernel no despertaba a quien esperaba cuando no se usa CAD.
- **Memoria interna y microSD mal detectadas:** se arregló con `vold.fstab` y `storage_list`.

## Levantar la radio

- `qmuxd`, `netmgrd` y 22 librerías del stock V10c.
- `libril-qc-1.so` pide símbolos de ICU 4.4 (`_44`) y Jelly Bean trae ICU 48: se renombraron siete en el binario.
- Los servicios estaban en `class late_start`, que en este equipo nunca arranca. Pasaron a `main`.
- `apversion` esperaba un identificador que empezara por `LGP`; este módem responde `LGE400g`.

Con eso: SIM lista, señal y registro en Movistar Perú con HSDPA.

## Al marcar, `rild` moría

El registro funcionaba, pero cada llamada terminaba en `SIGSEGV` dentro de `qcril_cm_callsvc_request_dial`.

Mi primera hipótesis fue que faltaba un campo: CM7 envía un entero extra en `dial()` y CM10.1 no. Parchear el jar no cambió nada, y el desensamblado de `libril.so` explicó por qué: nunca lee ese entero.

El fallo estaba entre los dos blobs. `libril` deja el puntero `uusInfo` de `RIL_Dial` en el offset 8, y `libril-qc-1` lo lee en el 12. Lo que hay ahí es basura de la pila. La corrección es cambiar cinco instrucciones:

```
ldr r3, [r3, #12]   ->   ldr r3, [r3, #8]     (db 68 -> 9b 68)
```

Después de eso la llamada saliente llegó a timbrar.

## Estado

**La radio ya está en la ROM.** Tras un reinicio levanta sola: SIM lista, registro HSDPA y la línea de baseband. Para eso los servicios pasaron a `class main` y el baseband se vuelve a leer cuando Android termina de arrancar, porque el framework lo pisaba durante el arranque.

Probado en el E400g: llamada saliente hasta timbrar (la SIM no tenía saldo) y **llamada entrante con audio en ambos sentidos**. La entrante la hice con la radio montada a mano, con los mismos binarios que ahora van en la ROM. Faltan los SMS y los datos móviles.

## Código

Todo está en la rama `cm-10.1`:

- [Device tree](https://github.com/chijure-android-system-development/android_device_lge_e400/tree/cm-10.1)
- [Kernel 3.4](https://github.com/chijure-android-system-development/lge-kernel-lproj/tree/android-msm-3.4-jb4.2-e0)
- [Blobs](https://github.com/chijure-android-system-development/android_vendor_lge_e400/tree/cm-10.1), ya con la radio stock y los parches

La historia del kernel está en [el port de la placa]({{< relref "port-kernel-34-lg-l3.md" >}}).
