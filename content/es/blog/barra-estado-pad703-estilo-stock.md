---
title: "La barra de estado de la PAD703: copiar la de fábrica en CM7"
date: 2026-12-18
description: "La barra de CM7 para tablet no me convencía. Medí la del firmware de fábrica de la PAD703 y la reproduje con un overlay y un parche de unas 30 líneas, inerte en otros equipos."
tags: [android, allwinner, a10, cm7, gingerbread, systemui]
---

En la **BRONCHO PAD703** ([el port está aquí]({{< relref "twrp-y-cm7-allwinner-a10.md" >}})) el CM7 funcionaba, pero su interfaz de tablet no me gustaba: CM dibuja una barra con botones grandes **abajo**. Reflasheé el firmware de fábrica para mirar cómo lo hace el original, y decidí copiarlo en el código en vez de aceptar el de CM.

> **Estado:** ya corre en la tablet. La barra se ve como la de fábrica en horizontal y en vertical, y los botones de volumen − y + responden. Lo que falta está en *Pendiente*.

## La barra de fábrica, medida

Todas las capturas salen del `fb0`, porque Gingerbread no tiene `screencap`. La barra es una sola franja de 38 px arriba y es igual en horizontal y en vertical:

![Escritorio de fábrica en horizontal](/img/pad703-stock/horizontal-escritorio.png)

![Escritorio de fábrica en vertical](/img/pad703-stock/vertical-escritorio.png)

- **Izquierda:** inicio, el icono de USB y el de depuración.
- **Derecha:** batería, reloj, volumen −, volumen +, menú y atrás.
- Con el panel de notificaciones desplegado, la izquierda pasa a mostrar la **fecha completa** y la derecha no cambia.

![Panel de notificaciones en vertical](/img/pad703-stock/vertical-notificaciones.png)

Como el firmware es el de la misma tablet, pude sacar su `SystemUI.apk` y decodificarlo: el layout es un `LinearLayout` horizontal con un `ImageButton` de 38×38 por botón, con 12 dip de margen. Es mucho más simple que la barra de CM.

## Cómo está hecha la de CM7

CM7 reemplaza la barra de AOSP por `CmStatusBarView`. Los botones táctiles (`status_home`, `status_menu`, `status_back`…) viven dentro de un contenedor `buttons` que el código **mueve** a la izquierda o a la derecha según un ajuste, y **repone sus fondos** (`_top` o `_bottom`) cada vez que cambia la posición. Eso significa que no basta con cambiar el layout: el código volvería a poner sus iconos encima de los míos.

## El cambio

Tres piezas, todas dentro del árbol del dispositivo:

1. **Un layout en el overlay** (`overlay/.../SystemUI/res/layout/status_bar.xml`) con el orden de fábrica. Los controles de CM que su código espera encontrar (búsqueda, red rápida, ocultar, separadores) siguen en el layout, pero dentro de un contenedor oculto.
2. **Los iconos de fábrica**, 38×38 con su estado pulsado, y `status_bar_height` a 38 dip, con la barra arriba (`cm_default_bottom_status_bar=false`).
3. **Un parche de unas 30 líneas** en `CmStatusBarView`: dos botones opcionales de volumen que inyectan `KEYCODE_VOLUME_DOWN` y `KEYCODE_VOLUME_UP`, y un `return` antes de reponer los fondos. El "modo fábrica" se activa **solo si el layout define esos dos botones**; en cualquier otro dispositivo el layout no los tiene y el parche no hace nada.

Esa condición es lo que lo hace seguro en un árbol compartido: ningún otro equipo cambia su comportamiento y el parche se instala y se desinstala con el mismo `apply-patches.sh` que el resto.

## El resultado en la tablet

El CM7 con el overlay, en horizontal y en vertical. Es la misma franja de 38 px arriba, con inicio a la izquierda y wifi, señal, batería, reloj, volumen −/+, menú y atrás a la derecha, y sin la barra grande de abajo:

![CM7 con la barra de fábrica, horizontal](/img/pad703-cm7/horizontal-escritorio.png)

![CM7 con la barra de fábrica, vertical](/img/pad703-cm7/vertical-escritorio.png)

Los botones de volumen − y + abren el panel de volumen y cambian el nivel. El giro funciona en horizontal y en vertical.

## Lo que costó descubrir

| Problema | Causa | Salida |
|---|---|---|
| `input swipe` no existe | El `input` de Gingerbread solo tiene `text` y `keyevent` | `sendevent` sobre el táctil, con la pantalla **encendida** |
| Las capturas en vertical salían giradas | El `fb0` es el panel físico: el contenido vertical llega girado 90° | Girar el PNG 90° en el PC |
| Una captura salió toda negra | La pantalla se había apagado por tiempo | `svc power stayon true` mientras se captura |
| El nuevo firmware no cabía en nuestro esquema | El 2.3.4 oficial arranca el kernel desde `nanda/linux/bImage` y pone el `system` en `nandc`; el ICS usa `nandc` para el `boot` | Respaldar todo y volver al ICS antes de flashear nada |

La última fila es una advertencia: el zip de CM7 escribe el `boot.img` en `nandc`, y en el esquema del 2.3.4 **ese es el system**. Flashearlo ahí lo habría borrado.

## Pendiente

- *Ver si la barra con el panel desplegado debe mostrar la fecha como la de fábrica; ahora no lo hace.*
