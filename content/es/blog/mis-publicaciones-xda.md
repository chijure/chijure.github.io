---
title: "Todo lo que publiqué en XDA: ROMs, kernels y recoveries (2014-2026)"
date: 2026-12-27
description: "Doce años de desarrollo para teléfonos LG, Huawei y Alcatel: qué trae cada publicación, qué funcionaba, qué no y dónde está."
tags: [android, xda, roms, kernel]
draft: false
---

Entre 2014 y 2026 abrí 46 hilos de desarrollo en [XDA](https://xdaforums.com): ROMs, kernels, recoveries, guías y mods. Este es el recorrido, equipo por equipo, con lo que cada publicación traía y lo que quedó pendiente.

## En resumen

- **2014-2015:** primeros kernels propios (Phoenix), mods para MediaTek y el recovery Carliv para el Huawei Y220.
- **2015-2016:** la etapa del LG L1 II: CyanogenMod 10 y 11, cuatro recoveries, dos kernels y las guías para llegar hasta ahí.
- **2016-2018:** kernels para el LG G3 Stylus y Alcatel POP C, y tres ROMs para *corsica*.
- **2026:** vuelta a los equipos antiguos, con árboles de dispositivo nuevos y cada función probada en hardware real.

Lo más visto sigue siendo [CyanogenMod 11 para el L1 II](https://xdaforums.com/t/rom-unofficial-single-dual-cyanogenmod-11-for-l1-ii.3225613/), con unas 51 000 vistas, seguido de LineageOS 11 para *corsica* (22 000).

## Los trabajos de 2026

### LG L20 D100 (MediaTek MT6572)

- [Guía de root y desbloqueo](https://xdaforums.com/t/guide-how-to-root-and-unlock-the-bootloader-lg-l20-d100-mt6572.4815122/): root con PurpleDrake, aprovechando el recovery de copia de seguridad de LG, y un parche de **4 bytes** al LK para que arranque recoveries sin firma. No borra datos y se puede revertir. Solo firmware V10a.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-l20-d100.4815123/): con el kernel stock y ajustado a la pantalla real de 240x320. Backup y restauración verificados por MD5.
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-l20-d100.4815125/): una ROM Android 4.4.4 con llamadas, SMS, datos HSPA, Wi-Fi, Bluetooth, radio FM y GPU por hardware. **Beta:** la cámara puede cerrarse si se dispara antes de que termine de abrir, el reloj de bloqueo a veces se ve roto y faltan confirmar GPS, A2DP y el audio en llamada.

Lo conté paso a paso en [el root]({{< relref "purpledrake-lg-l20.md" >}}), [el parche al LK]({{< relref "lk-d100-hipotesis-refutada.md" >}}) y [LineageOS 11]({{< relref "lineageos-11-lg-l20.md" >}}).

### LG G2 Mini LTE D625 (NVIDIA Tegra 4i)

Un G2 Mini que no es Snapdragon, así que nada de los ports del D620 le sirve.

- [Desbloqueo del bootloader](https://xdaforums.com/t/guide-how-to-unlock-the-bootloader-lg-g2-mini-lte-d625-tegra-4i.4805319/): dos instrucciones parchadas en el EBT (tres bytes) para saltar la verificación de firma, instaladas con `nvflash` desde APX.
- [TWRP 3.1.1-1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-1-for-lg-g2-mini-lte-d625.4805322/): arregla el cuelgue al respaldar `/system` en archivos divididos, las líneas blancas sin USB y el borrado de datos que LG pide al entrar por teclas.
- [LineageOS 11](https://xdaforums.com/t/rom-unofficial-4-4-4-lineageos-11-for-lg-g2-mini-lte-d625.4805323/): la **primera ROM personalizada** para este modelo, con kernel 3.4.65 compilado de las fuentes GPL. La GPU rinde como en el stock (79 FPS contra 78,6). Pendiente: confirmar 4G y GPS a cielo abierto; con señal débil pueden perderse llamadas en reposo.

### LG Optimus L3 E400 (Qualcomm MSM7x27A)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-lg-optimus-l3-e400.4806727/): árbol de dispositivo nuevo, con el objetivo de igualar al stock V10c. Kernel stock con **una sola instrucción** parchada para que la radio FM no se cuelgue. Funcionan llamadas, SMS, datos, cámara, sensores, suspensión profunda y USB OTG. Pendiente: GPS con posición fija y consumo en reposo largo.
- [CyanogenMod 10.1](https://xdaforums.com/t/rom-unofficial-4-2-2-cyanogenmod-10-1-for-lg-optimus-l3-e400.4815408/): Android 4.2.2 con el **kernel 3.4 compilado de las fuentes** y la radio del stock V10c. Beta: registra en la red, marca llamadas, cámara, WiFi y carga apagado. Sin audio Bluetooth ni radio FM, video a 352x288, y falta confirmarlo en un segundo equipo.
- [TWRP 3.1.1-0.3](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-3-for-lg-optimus-l3-e400.4806725/): el recovery con el que se instalan las dos ROMs.

Antecedentes: [USB OTG sin pin de ID]({{< relref "usb-otg-e400.md" >}}), [los datos móviles]({{< relref "datos-moviles-e400-ril.md" >}}), [el kernel 3.4]({{< relref "kernel-34-lg-l3.md" >}}) y [la radio en CM10.1]({{< relref "cm101-radio-lg-l3.md" >}}).

### LG Optimus Pro C660 (MSM7227T, con teclado)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-lg-optimus-pro-c660.4808154/): kernel 2.6.35 reconstruido. Teclado QWERTY sin teclas fantasma, cámara de 2048x1536, radio FM, datos HSDPA y zona Wi-Fi. **Beta** probada en una sola unidad: MMS no funciona, el altavoz quedó mudo en mi equipo (probablemente hardware) y la hora hay que ponerla a mano sin NITZ.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-lg-optimus-pro-c660.4808153/): el reto era el tamaño. La partición de recovery tiene solo **5 MB**, así que corre sobre un kernel 2.6.35 recortado.

Relacionado: [TWRP en 5 MB]({{< relref "twrp-5mb-c660.md" >}}) y [USB OTG en el C660]({{< relref "usb-otg-c660.md" >}}).

### Huawei Y220-U05 (MediaTek MT6572, NAND)

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-2-3-7-cyanogenmod-7-for-huawei-y220-u05.4805983/): kernel 3.4.5 compilado de fuentes con los componentes stock. Llamadas, SMS, A2DP, radio FM, video por hardware y anclaje USB. Sin manos libres Bluetooth.
- [CyanogenMod 10.1](https://xdaforums.com/t/rom-unofficial-4-2-2-cyanogenmod-10-1-for-huawei-y220-u05.4806135/): en vez de forzar los blobs de Gingerbread, usa el userspace 4.2.2 de otro Huawei con el mismo chip, el Y330-U01. **No se parchó el framework.** Funcionan llamadas (también por auricular Bluetooth), datos, Wi-Fi, cámara y video. Sin radio FM; el video se decodifica por software.
- [TWRP 3.1.1-0.1](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-0-1-for-huawei-y220-u05.4805984/): con soporte UBIFS; restaurar system, data, cache y boot tarda 48 segundos.

Más detalle en [TWRP primero]({{< relref "y220-twrp-primero.md" >}}) y [el kernel del Y220]({{< relref "kernel-y220.md" >}}).

### Huawei Y210

- [CyanogenMod 7](https://xdaforums.com/t/rom-unofficial-cyanogenmod-7-for-huawei-y210.4792457/): **estable**. Aceleración Adreno 200, con el envío de cuadros bajando de 29,5 ms a 3 ms, y un arreglo en el kernel para que el Wi-Fi siga funcionando tras la suspensión, algo que falla en el stock. Sin video HD: este hardware no tiene codificador para 640x480.
- TWRP 3.1.1 ([publicación de junio](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-for-huawei-y210.4792355/) y [de abril](https://xdaforums.com/t/recovery-unofficial-twrp-3-1-1-for-huawei-y210.4784445/)): para los modelos Y210-0010 y Y210-2010.

### LG E450g

- [Parche LK para recoveries sin firmar](https://xdaforums.com/t/dev-lg-e450g-lk-uboot-patch-to-boot-unsigned-recovery-images.4791303/), sobre MediaTek MT6575.

## La etapa del LG L1 II (2015-2016)

Fue el equipo con el recorrido más completo, de rootearlo a tener Android 4.4.

**Guías:** [root con Framaroot](https://xdaforums.com/t/guide-how-to-root-lg-l1-ii-e410-11-15.3240380/), [desbloqueo del bootloader](https://xdaforums.com/t/guide-how-to-unlocking-the-bootloader-lg-l1-ii-e410-11-15.3240392/) e [instalar desde recovery](https://xdaforums.com/t/guide-how-to-install-in-recovery-lg-l1-ii-e410-11-15.3240400/).

**Recoveries:** [CWM 6.0.5.1](https://xdaforums.com/t/recovery-cwm-6-0-5-1-for-lg-l1ii.3225607/) y su versión [táctil](https://xdaforums.com/t/recovery-cwm-6-0-5-1-touch-for-lg-l1ii.3240413/), compilados sobre las fuentes de CyanogenMod 11; [PhilZ Touch](https://xdaforums.com/t/recovery-l1ii-cwm-advanced-edition-philz-touch.3240411/) y [TWRP 2.8.0.1](https://xdaforums.com/t/recovery-twrp-2-8-0-1-for-lg-l1ii.3296365/).

**ROMs:**

- [CyanogenMod 11](https://xdaforums.com/t/rom-unofficial-single-dual-cyanogenmod-11-for-l1-ii.3225613/) (Android 4.4.4): teléfono, SMS, Wi-Fi y GPS funcionaban; cámara, video por hardware y Bluetooth, no.
- [CyanogenMod 10 beta 2](https://xdaforums.com/t/rom-unofficial-cyanogenmod-10-for-l1-ii-beta2.3381649/): al revés, con cámara, Bluetooth, sensores y video por hardware, pero **sin GSM** ni radio FM. Con PecanCM, Caio99BR y ensarman.
- [CM10 Door ROM](https://xdaforums.com/t/l1-ii-rom-port-jzo54k-4-1-2-cm10-door-rom-build-5-2.3455808/): port basado en el trabajo original de Jonas Cardoso, con teléfono y cámara.

**Kernels Phoenix:** la [versión 01](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-01-kernel-phoenix.3127543/) y la [07](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-07-phoenix-2015-07-23.3128510/), sobre Linux 3.4.13 de las fuentes LG v10g, compilado con GCC 4.7 de SaberMod: overclock a 1,4 GHz, zRAM, F2FS, exFAT, NEON y varios planificadores de E/S.

**Detalles:** logos de arranque [KitKat](https://xdaforums.com/t/lg-l1-ii-lg-l3-ii-logo-kitkat-lg.3225633/) y [Lollipop](https://xdaforums.com/t/lg-l1-ii-lg-l3-ii-logo-lollipop-lg.3225631/), y [plantillas para capturas](https://xdaforums.com/t/lg-lx-series-templates-for-your-screenshots.3384476/) de la serie Lx.

## La familia de kernels Phoenix

| Equipo | Base | Lo principal |
| --- | --- | --- |
| [LG Optimus Me P350](https://xdaforums.com/t/kernel-phoenix-rc1.2944058/) (2014) | 2.6.32.9 | Overclock a 1,2 GHz, undervolt, swap |
| [LG L3 E400](https://xdaforums.com/t/l3-kernel-2-3-6-4-0-4-ver-01-phoenix-2015-07-27.3166168/) (2015) | 2.6.38.6 | OC a 1,2 GHz, carga rápida, zRAM, KSM |
| [LG L1 II](https://xdaforums.com/t/l1-ii-kernel-4-1-2-ver-07-phoenix-2015-07-23.3128510/) (2015) | 3.4.13 | OC de CPU y GPU, F2FS, exFAT |
| [LG L7 II](https://xdaforums.com/t/l7-ii-kernel-4-1-2-ver-02-phoenix-2015-08-10.3155106/) (2015) | 3.4.0 | Intelliplug, KSM, más de diez governors |
| [LG G3 Stylus](https://xdaforums.com/t/kernel-lp-3-10-84-lg-optimus-g3-stylus-mt6582-phoenix-v2.3501509/) (2016) | 3.10.84 | MT6582, control de sonido, F2FS; D693 y D693n |
| [Alcatel POP C1/C2/C3](https://xdaforums.com/t/kernel-3-4-5-alcatel-pop-c1-c2-c3-phoenix-kernel-v1.3538270/) (2017) | 3.4.5 | OC a 1,4 GHz, despertar por gestos, ajustes de Mali |

El de [Linux 3.4.107 para CM12/12.1](https://xdaforums.com/t/kernel-3-4-107-phoenix-v1-cm12-12-1-aosp.3176225/) (2015) completa la serie.

## Otras publicaciones

- **LG L3:** [Aroma Installer](https://xdaforums.com/t/l3-e400-aroma-installer.3123094/), compilado de fuentes.
- **Huawei Y220:** [Carliv Touch Recovery 2.1](https://xdaforums.com/t/recovery-carliv-touch-recovery-v2-1-for-huawei-ascend-y220.2890448/) (2014), compilado sobre el kernel stock.
- **corsica (2018):** [LineageOS 11](https://xdaforums.com/t/rom-unofficial-single-dual-lineageos-11-for-corsica.3760745/), [LineageOS 12.1](https://xdaforums.com/t/rom-unofficial-single-dual-lineageos-12-1-for-corsica.3777639/) y [PAC-ROM 4.4.4](https://xdaforums.com/t/rom-unofficial-kitkat-4-4-4-corsica-pac-rom-4-4-4-rc-1.3767209/).
- **MediaTek (2014):** [SCSR-Script](https://xdaforums.com/t/mod-tweak-scripts-scsr-script-optimizing-mediatek-devices-2-3.2901737/) y [Media Blass Tuner](https://xdaforums.com/t/mod-media-blass-tuner-tek-for-mediatek-devices.2916213/).

## Una advertencia

Los enlaces de descarga de los hilos antiguos pueden haber caducado. Antes de flashear cualquier cosa, confirma el modelo exacto y haz una copia de seguridad.
