---
title: "El análisis estático decía que no había firma. Una prueba en hardware lo desmintió"
date: 2026-12-19
description: "Rastreé el bootloader LK del LG L20 (D100) con radare2 y concluí que el recovery no se verificaba. Una prueba de un byte en hardware real demostró que sí — y mostró por qué conviene probar antes de confiar en el desensamblado."
tags: [android, bootloader, mediatek, mt6572]
draft: false
---

Después del [parche al LK del L50]({{< relref "parche-lk-mediatek.md" >}}), el **LG L20 (D100)** parecía el candidato obvio para repetir la receta: mismo SoC {{< g "mt6572" "MT6572" >}}, mismo string `"Boot Certificate Cannot Be Verified!!!"` en el binario, incluso la misma placa `muse72_s5_kk` que ya aparecía documentada en el kernel fuente del D213. Comparé los dos {{< g "lk" "LK" >}} byte a byte: **256.122 de 524.288 bytes difieren**. No es el mismo build — cada placa se compiló por separado — así que esta vez no había atajo: tocaba desensamblar desde cero.

## Encontrar el punto de entrada sin saber la dirección de carga

Lo primero que falta en un LK sin símbolos es la dirección donde corre en RAM. La until encontré sin adivinar: el propio binario trae una rutina de auto-relocación al principio — compara su dirección de ejecución actual contra la dirección para la que fue enlazado, y si no coinciden, se copia a sí mismo. Esa comparación usa un valor embebido (`link_base = 0x80020000`) que es exactamente la dirección real de carga. La confirmación llegó sola: el tamaño de esa copia coincidía, byte por byte, con el campo `size` de la cabecera del archivo. Dos cálculos independientes dando el mismo número no es casualidad.

## Un dispatcher, tres particiones, muchas ramas

Con `radare2` ubiqué el dispatcher central: una función de 1454 instrucciones que decide, según un modo numérico, si cargar `BOOTIMG`, `RECOVERY` o `FACTORY`. Seguí el camino de `BOOTIMG` hasta el final y encontré exactamente el patrón esperado: abre la partición, la lee, llama a una función de verificación, y si el resultado es distinto de cero, imprime `"Boot Certificate Cannot Be Verified!!!"` y devuelve error. Ese es el guardián real.

Seguí el camino de `RECOVERY` con la misma atención — y no until. Abre la partición, la lee, revisa un par de flags de error de E/S, y termina con un mensaje de **profiling** (`"load recovery.img takes %d ms"`), no de error. Ninguna llamada a la función de verificación en todo el trayecto.

Conclusión, en ese momento: **el recovery no se firma en este build.** Si era cierto, no hacía falta ningún parche al LK — bastaba con flashear un recovery propio directamente.

## La prueba que lo desmintió

Antes de confiar en esa conclusión, la puse a prueba de la forma más barata posible: tomé una copia del recovery de stock (no el original, que ya estaba respaldado con su SHA256), alteré **un solo byte** dentro del kernel real — no en la cabecera, no en el relleno —, la flasheé, y reinicié a recovery.

Pantalla de error de certificación. La hipótesis estaba equivocada.

La causa más probable: la verificación de `RECOVERY` no vive en el mismo dispatcher que rastreé — probablemente ocurre dentro de las funciones de apertura o lectura de partición que sí llamé pero no abrí por completo (`fcn.800223cc`, `fcn.800228c8`), o en un módulo de más bajo nivel (`sec_boot.c`, que aparece referenciado en cadenas de texto del binario pero cuyas referencias cruzadas el analizador automático no logró resolver). El rastreo estático se quedó corto en un punto donde no había forma de saberlo sin probar.

## Por qué la prueba era segura de hacer

Todo el experimento tocó una sola partición (`/dev/recovery`), nunca el bootloader (`/dev/uboot`). El arranque normal de Android, que depende solo del LK y de `BOOTIMG`, nunca estuvo en riesgo — y así fue: el teléfono quedó atascado en la pantalla de error de certificación al intentar entrar a recovery, pero un reinicio normal volvió a Android sin problema. Con el recovery de stock restaurado desde el backup y el SHA256 verificado byte a byte, el experimento no dejó ningún cambio permanente.

## Qué queda pendiente

El punto exacto donde `RECOVERY` se verifica sigue sin ubicar. La pista más prometedora: seguir el rastro dentro de las funciones de apertura/lectura de partición hasta encontrar dónde delegan en el módulo de secure boot, en vez de asumir —como hice la primera vez— que la ausencia de una llamada visible significa ausencia de verificación.
