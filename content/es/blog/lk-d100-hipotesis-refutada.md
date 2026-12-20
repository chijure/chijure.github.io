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

## Segunda ronda: rastreo completo, mismo resultado

Volví sobre la pista pendiente del primer intento con más paciencia: en vez de limitarme al dispatcher, rastreé instrucción por instrucción las funciones de apertura y lectura que `RECOVERY` sí llama. Encontré algo que el primer pase no vio — varias de esas funciones invocan a otras no por dirección fija (`bl`), sino a través de un puntero a función guardado en una estructura (`blx r1`), resuelto en tiempo de ejecución. Es exactamente el tipo de llamada que un rastreo de referencias cruzadas estándar no detecta, y explicaba por qué la primera búsqueda había salido limpia.

Seguí esa indirección hasta el final: resultó ser un lector genérico de bloques de E/S, sin criptografía, con un valor por omisión que se saca de una tabla de punteros compartida y que es idéntico al que usan *otras* particiones sin firma. Confirmé además, con una búsqueda binaria directa de la dirección de la función de verificación de `BOOTIMG` en todo el archivo, que esa dirección nunca aparece como dato en ningún otro lugar del binario — es decir, nunca se guarda como puntero para ser llamada desde otro sitio. Es una vía completamente aislada.

También encontré, en otra zona del binario que el análisis automático nunca había tocado, cadenas de texto que mencionaban "verificar firma" y una partición de nombre `SECRO`. Pareció el hallazgo decisivo — hasta que miré los bytes crudos: no era una rutina criptográfica, era una tabla CRC32 estándar (reconocible por su primer valor, `0x77073096`, el de cualquier tabla CRC-32 IEEE 802.3). Y `SECRO` en el vocabulario de MediaTek suele referirse a la verificación del firmware del módem/radio, no del recovery. Pista descartada.

## Qué queda pendiente

El punto exacto donde `RECOVERY` se verifica sigue sin ubicarse, pese a un rastreo mucho más exhaustivo que en el primer intento. Lo que sí quedó más firme: la cadena de verificación de `BOOTIMG` está completamente aislada y confirmada de punta a punta, y dos pistas razonables (las indirecciones de función y la zona `SECRO`) quedaron descartadas con evidencia, no por suposición. Seguir a mano con desensamblado estático lineal está dando rendimientos decrecientes — hay zonas del binario que ni siquiera se decodifican de forma confiable sin un desensamblador que siga el flujo de ejecución real. El siguiente paso con más probabilidad de éxito ya no es leer más bytes, sino trazar el arranque en vivo.

## Tercera ronda: Ghidra, una prueba que confunde, y el parche que sí funcionó

Instalé Ghidra (en modo headless, con un JDK 21 portátil porque el sistema solo tenía Java 8) y le pasé las ~950 direcciones de función que `radare2` ya había identificado, para que las desensamblara como Thumb antes de correr su propio análisis. La diferencia fue inmediata: donde antes tenía que reconstruir el flujo de control a mano, leyendo instrucciones una por una, ahora tenía pseudocódigo en C limpio para cada función.

Eso resolvió algo que el desensamblado lineal había estado confundiendo sin que me diera cuenta: dos bloques de código *adyacentes* en el dispatcher, que yo había leído como una sola secuencia, en realidad eran dos ramas distintas del mismo `switch` sobre la variable de modo — una para `modo == 2` (asociada a `bnr_recovery`, que valida la partición `RECOVERY` sin criptografía) y otra para `modo == 200` (que valida `BOOTIMG` dos veces, también sin criptografía). Ninguna de las dos llama a la función de verificación real — esa solo se invoca para los modos `{0, 2, 3, 7}`, y siempre contra la partición `BOOTIMG`, nunca contra `RECOVERY` directamente.

Con esa claridad, hice la prueba que llevaba tiempo pendiente: compilé un recovery propio (ver más abajo) y lo flasheé sin tocar el bootloader. El resultado contradijo la lectura que acababa de hacer: aunque `BOOTIMG` nunca se tocó, apareció **exactamente** el string que ya conocíamos, `"ERROR : Boot Certification Verification"`. La verificación criptográfica de `BOOTIMG` se disparó por un cambio que solo afectó a `RECOVERY`. La explicación más simple es que ese chequeo no cubre solo los bytes crudos de `BOOTIMG`, sino un hash combinado que también depende del contenido de `RECOVERY` — un diseño de cadena de confianza que no es inusual en firmware de operador, pensado justo para que remplazar una partición sola no baste.

## Un camino de recuperación rápido, por si acaso

Antes de arriesgar nada sobre el bootloader necesitaba una forma de recuperarlo que no dependiera de que Android o la LK arrancaran. La encontré en `mtkclient` (la herramienta libre que habla el protocolo de BootROM/Preloader de MediaTek): con el equipo completamente apagado y conectado sosteniendo Vol-, entra en modo *download* incluso con la LK totalmente colgada, y permite leer o escribir cualquier partición en segundos. Tuve que agregar manualmente el VID/PID que usa el modo de diagnóstico de LG (`1004:61f1`, no el genérico de MediaTek) a su tabla de dispositivos conocidos, pero una vez hecho eso, restaurar `/dev/recovery` desde el backup verificado tomó menos de cinco segundos. Esa misma vía quedó lista como red de seguridad para el bootloader.

## El parche

Con esa red de seguridad en su lugar, localicé la función exacta que hace la llamada criptográfica (`FUN_8003f0e0`, un wrapper de 32 instrucciones) y la reemplacé por dos instrucciones: `movs r0, 0; bx lr` — devuelve éxito incondicionalmente, sin tocar nada más del binario. Cuatro bytes cambiados sobre 524.288.

El resultado: arranque normal de Android, sin cambios. Y al flashear el recovery propio y reiniciar a él: **ya no apareció el error de certificación**, `adb` detectó el dispositivo corriendo el recovery compilado (`ro.build.display.id` coincidía exactamente con el build propio), con acceso root. La pantalla queda en negro — pendiente de depurar, probablemente un tema de framebuffer/panel, no de arranque — pero el bloqueo que motivó este proyecto entero ya no existe.

## Qué sigue

Lo que arrancó hoy no es TWRP todavía: es el recovery propio de CyanogenMod 11 (estilo ClockworkMod), compilado en un árbol CM11 completo porque el `twrp-4.4` que tenía preparado resultó ser solo un esqueleto sin sincronizar. El siguiente paso es sincronizar el manifiesto mínimo de TWRP de verdad (hay un entorno Docker dedicado para eso) y resolver la pantalla negra.
