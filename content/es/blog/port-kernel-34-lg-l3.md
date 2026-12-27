---
title: "Portar el kernel 3.4 al LG L3: construir la placa que no existía"
date: 2026-12-27
description: "El LG L3 E400 no tenía placa para Linux 3.4. Así se creó: primeros arranques, pantalla, WiFi, audio, memoria y un reinicio cada diez minutos."
tags: [android, kernel, e400, qualcomm]
draft: false
---

El **LG Optimus L3 (E400)** salió con Linux 2.6.38. Para llevarlo a CM10.1 quise ponerle un {{< g "kernel" "kernel" >}} **3.4**, como el de sus hermanos L5 y L7. No había placa para él. Esta es la historia del port; los problemas de módem, sensores y cámara los conté aparte en [la entrada de noviembre]({{< relref "kernel-34-lg-l3.md" >}}).

## El equipo

| | |
| --- | --- |
| SoC | Qualcomm MSM7225A (placa `e0`) |
| RAM | 384 MB; el kernel ve 307 MB |
| Pantalla | 320x240, panel Tovis por EBI2 |
| Kernel de fábrica | 2.6.38.6 |
| Base del port | TeamHackLG `lge-kernel-lproj` |

## Elegir la rama

Empecé con la rama `kk` y cambié a la `jb42`. La `kk` solo trae {{< g "ion" "ION" >}}; la `jb42` trae además {{< g "pmem" "PMEM" >}}, que es lo que entendía el {{< g "gralloc" "gralloc" >}} de CM9, mi banco de pruebas para aislar el kernel.

El E400 entró como placa propia, `MACH_MSM7X25A_E0`, de la familia de la vee3 (L3 II). Reutiliza de ella Bluetooth, cámara, almacenamiento, WiFi y reguladores, y solo reemplaza tres archivos: la descripción de la máquina, la tabla de audio y el mapa de teclas. La vee3 queda intacta.

## Primeros arranques

Antes de tocar la partición de arranque, el kernel nuevo corrió en la de {{< g "recovery" "recovery" >}}. Lo que hubo que corregir:

- **Sin retroiluminación:** el E400 usa el chip BU61800, no el RT9396.
- **Bucle en modo carga:** sin `LGE_HANDLE_PANIC` el reinicio no dejaba motivo y el bootloader entraba a cargar una y otra vez.
- **Colores invertidos:** la secuencia de arranque del panel del L3 II no sirve. Porté la ILITEK del 2.6.38.
- **El táctil, en peligro:** el driver leía la versión del firmware como 0 e intentaba reflashear el chip, con borrado incluido. Quedó desactivado para el E0.
- **Luz de los botones:** en este equipo va por el PMIC (MPP3), no por el chip de retroiluminación.
- **Memoria de video:** reponer PMEM y dejar un solo *heap* de ION. Con cuatro, el kernel caía en bucle.

## El salto a CM10.1

El primer ZIP se quedaba en el logo de LG: `init.e0.rc` usaba el disparador `on emmc-fs`, que solo existe en el init de CM9. Con `on fs`, **Android 4.2.2 arrancó**.

### WiFi

El driver no se compila con el kernel: usé el `wlan.ko` del L5. Para que cargara, el kernel tuvo que coincidir con él en {{< g "vermagic" "vermagic" >}} y en los CRC de los símbolos, lo que obligó a apagar el trazado (cambiaba el tamaño de `struct module`). El resultado: 170 de 170 símbolos iguales. También necesitó el firmware del L5.

Al conectarse a una red, el teléfono entraba en pánico: el driver espera recibir el puntero del usuario en `SIOCSIWPRIV` y el kernel le pasaba `NULL`. Un parche en `wext-core.c`.

### Audio

No sonaba nada porque el sistema cargaba el HAL *stub* de AOSP, que acepta el audio y lo descarta. Con el HAL real salió sonido por el altavoz, pero no por los audífonos: mi `audio_policy.conf` perdía contra la copia genérica de `full.mk`, porque **gana la primera regla de copia**.

### Memoria

Con unos 300 MB utilizables, zram ayuda. El de este árbol dependía de x86, así que traje el driver del 2.6.38 y lo adapté a 3.4: 80 MB de swap comprimido.

### El logo que no avanzaba

Tras apagar a la fuerza, el teléfono se quedaba en el logo. El bootloader pide modo carga y `init` lanzaba `/charger`, que no estaba instalado: una línea comentada en `e400.mk` terminaba en `\` y se tragaba los paquetes siguientes.

## El reinicio cada diez minutos

El peor problema: un reinicio seco a los **612 segundos**, sin {{< g "panic" "panic" >}} y también en reposo.

La prueba que lo acotó fue poner el **mismo ramdisk** de CM10.1 sobre los dos kernels: con 2.6.38 aguantó 1850 segundos; con 3.4, siempre caía. Apagué doce opciones exclusivas del 3.4, el reposo profundo, el WiFi, el Bluetooth y el cargador. Nada cambió.

Desapareció al restaurar el firmware de fábrica completo, con el mismo kernel. No sé qué pieza fue, así que lo cuento como resuelto, no como explicado.

## Lo último: quince segundos de silencio

En diciembre, la grabadora entregaba archivos vacíos. El módem del E400 no usa el protocolo CAD, pero el driver `audmgr`, con CAD apagado, salía antes de avisar a quien esperaba. Cada activación de audio agotaba un plazo de **15 segundos**. Bastó un `wake_up()`.

## Los doce commits

| Commit | Cambio |
| --- | --- |
| `6bada0ef` | Placa E400 (`e0`) |
| `0353e625` | Táctil, luces y panel en los drivers compartidos |
| `65a82c34` | `audmgr`: saltar el protocolo CAD |
| `bc20b684` | zram para ARM |
| `2fa73316` | `cyanogenmod_e0_defconfig` |
| `12666c3d` | Parche de *wireless extensions* |
| `deb2e61d` | USB mass storage para OTG |
| `161cf74c` | Dos teclas táctiles: menú y atrás |
| `096f741b` | Servidor RPC que pide el GPS |
| `a36decf9` | Pines I2C de los sensores |
| `0747637e` | Alimentación del sensor de proximidad |
| `74c887be` | `audmgr`: despertar al que espera |

## Código

- [Kernel, rama `android-msm-3.4-jb4.2-e0`](https://github.com/chijure-android-system-development/lge-kernel-lproj/tree/android-msm-3.4-jb4.2-e0)
- [Device tree, rama `cm-10.1`](https://github.com/chijure-android-system-development/android_device_lge_e400/tree/cm-10.1)

Gracias a TeamHackLG, cuyo kernel y árboles de la serie L fueron la base de todo.
