---
title: "Un exploit del G3 de 2014 todavía abre teléfonos: root en el LG L20"
date: 2026-12-19
description: "PurpleDrake, el exploit que rooteaba el LG G3 en 2014 abusando de un modo de recuperación de bajo nivel, ya había servido para el L50 (D213). Hoy funcionó igual, sin cambios, en el L20 (D100)."
tags: [android, root, mediatek, mt6572]
draft: false
---

El [parche al bootloader LK]({{< relref "parche-lk-mediatek.md" >}}) ya verificado en el L50 ({{< g "mt6572" "D213" >}}) resuelve el **desbloqueo**: poder flashear un {{< g "recovery" "recovery" >}} propio. Pero antes de eso hace falta **root**, y ahí entra una herramienta mucho más vieja: **PurpleDrake**, de 2014, escrita originalmente para el LG G3 por iomonster, jcase y autoprime. El mismo exploit, sin tocar una línea, funcionó hoy en el **LG L20 (D100)**.

## Un modo de recuperación pensado para soporte técnico, no para el usuario

LG tiene, en el firmware de esta generación de teléfonos, un modo de arranque alterno invocable con `adb reboot --bnr_recovery` (backup & restore). Al entrar, un servicio llamado `brd` corre como **root** y espera que alguien le empuje por {{< g "adb" "adb" >}} un archivo tar a `/temp/start_restore`, que extrae tal cual. Es, en esencia, una herramienta de soporte técnico sin ninguna autenticación: cualquiera con acceso a `adb` puede enviarle el archivo que quiera.

PurpleDrake abusa de esto en dos pasos. Primero empuja un tar con `fakesu`, un binario con el bit setuid puesto, que da una root temporal sin tocar nada del sistema. Con esa root temporal confirmada, empuja un segundo tar — el **permaroot** — que instala `su` y `daemonsu` en `system/xbin` y agrega un `install-recovery.sh` al arranque. Root persistente, sin reiniciar en ningún punto intermedio.

## Por qué el bootloader bloqueado no estorba

A diferencia del parche al LK, esto no toca `boot.img` ni su firma: todo el trabajo ocurre escribiendo directamente en `/system` desde la root que ya da el modo `--bnr_recovery`. Dos condiciones del firmware stock hacen que esto funcione sin tropezar con la verificación de arranque:

- El `fstab` no monta `/system` con `dm-verity`, así que modificarlo no rompe ninguna cadena de firmas.
- El `init.rc` stock ya define `service flash_recovery /system/etc/install-recovery.sh`, pensado originalmente para que LG pudiera reinstalar su propio recovery tras una actualización. PurpleDrake reutiliza exactamente ese gancho para lanzar `daemonsu` en cada arranque.

## De un script de 2014 a tres comandos

El lanzador que trae PurpleDrake es un asistente interactivo en bash, con su propio `adb` de 2014 empaquetado para Mac, Windows y Linux. En un Ubuntu moderno ese `adb` viejo depende de `libcrypto.so.1.0.0` (OpenSSL 1.0.0), que ya no existe, y falla en silencio quedándose en "Waiting for device…" para siempre. El arreglo, ya aplicado cuando se verificó en el L50, es reemplazar esa ruta por el `adb` del sistema:

```bash
sed -i 's|$ADBPATH/adb|adb|g' assets/purpledrake_main.sh
```

Con eso resuelto, el procedimiento completo son tres `adb push` y unas comprobaciones:

```bash
adb reboot --bnr_recovery
adb shell "ps | grep brd"                     # confirma el modo vulnerable

adb push start_restore /temp/start_restore
adb push temproot.bin   /temp/start_restore
adb shell "ls -l /temp/fakesu"                # confirma temproot

adb push permaroot.bin /temp/start_restore
adb shell "ls -l /system/xbin/su"             # confirma permaroot

adb reboot
adb shell "su -c id"                          # uid=0(root) gid=0(root)
```

## Resultado, el mismo en dos teléfonos distintos

| Teléfono | Firmware | `su -c id` | `daemonsu` |
|---|---|---|---|
| LG L50 (D213) | V10c | `uid=0(root)` | 3 procesos (`mount:master`, `master`, `0`) |
| LG L20 (D100) | V10a | `uid=0(root)` | 3 procesos (`mount:master`, `master`, `0`) |

Cero cambios en el exploit entre un modelo y otro: a diferencia del LK, donde cada teléfono tiene su propio binario compilado y su propio desplazamiento de bytes que encontrar, `bnr_recovery` vive en una capa que LG parece haber reutilizado igual durante años y a lo largo de varias familias de chip. Lo único específico del L20 fue confirmar que el proceso `brd` seguía ahí.

## Qué sigue

Con root persistente, el siguiente paso es el que ya tiene receta: localizar en el LK del D100 la misma comparación de firma que se parchó en el D213, y confirmar si el fstab y el `init.rc` de este firmware se comportan igual que los del L50 a la hora de portar TWRP. Si el L20 resulta tan parecido al L50 en esto como lo fue en el exploit de root, debería ser la parte más corta de las tres.
