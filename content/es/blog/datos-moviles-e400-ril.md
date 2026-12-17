---
title: "Datos móviles en el LG L3: el RIL stock habla otro idioma"
date: 2026-12-17
description: "Con CM7 en el E400 la señal y las llamadas iban, pero los datos se quedaban en CONNECTING. Un volcado del parcel del RIL mostró por qué."
tags: [android, ril, e400]
draft: false
---

En el **LG Optimus L3 (E400)** con {{< g "cm" "CyanogenMod" >}} 7 funcionaban la SIM, las llamadas y los SMS, pero los datos móviles se quedaban en `CONNECTING` para siempre. La radio sí levantaba la interfaz `rmnet0`; el fallo estaba en el lado Java.

## El síntoma

`DataConnection.onSetupConnectionCompleted` lanzaba una `NumberFormatException`. El framework de {{< g "gingerbread" "Gingerbread" >}} esperaba que la respuesta de `SETUP_DATA_CALL` fuera tres cadenas: `{cid, ifname, ip}`. La `libril` del stock V10c contesta con el formato de RIL versión 6, así que el framework leía campos desplazados.

## La hipótesis equivocada

Mi primer parser suponía un campo `suspendRetryTime`, como en versiones posteriores del RIL. No existe. Lo vi al volcar el parcel crudo de la respuesta en el log. El orden real es:

```
version, num, y por cada llamada:
status, cid, active, type, ifname, addresses, dnses, gateways
```

Sin ese volcado habría seguido ajustando el parser a ciegas.

## El arreglo

Está en `LGEQualcommUiccRIL`, que ya existía en el device tree para el estado de la tarjeta:

- `processSolicited` mira el número de serie de la respuesta. Si la petición es `SETUP_DATA_CALL` y no hay error, la interpreta con un parser propio. Si no, rebobina el parcel y deja que lo procese la clase base.
- `responseSetupDataCall` devuelve `{cid, ifname, primera dirección}`, o nulo si `status` no es 0, y en ese caso la petición termina con `GENERIC_FAILURE`.
- `responseDataCallList` lee el mismo formato para `DATA_CALL_LIST_CHANGED`.

Las clases viven en el mismo paquete que `RIL.java`, así que acceden a `mRequestsList` y a `RILRequest` sin tocar el framework.

## El APN

Faltaba también el APN. La lista de CM no traía el de Movistar Perú con sus credenciales, así que lo saqué del firmware stock (`movistar.pe`, usuario y clave, autenticación PAP) y lo puse en un `apns-conf.xml` del device tree. Ese archivo tiene que copiarse **antes** de `gsm.mk` en el `.mk` del producto, porque el sistema de compilación se queda con la primera regla de copia para un destino.

## Qué comprobé

Con el zip final: datos móviles conectados con `rmnet0` activa, llamadas entrantes y salientes, SMS y altavoz. El MMS no lo probé.

## La lección

Un blob stock no es una versión de RIL cualquiera: habla la que trae. Antes de escribir un parser, volca la respuesta real.
