---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - Source/Destination Check
  - Comprobación origen-destino
---

# Source/Destination Check (comprobación origen/destino)

Volver a [[00 - Conceptos y siglas]].

## Qué es

Una comprobación que hace que el ECS **solo procese el tráfico dirigido específicamente a él**. Si un paquete no va destinado a su IP, lo descarta.

## Valores

- **Habilitada por defecto** ✅
- Se debe **deshabilitar** si el ECS:
  - actúa como **servidor SNAT** (reenvía tráfico de otros), o
  - tiene una **Virtual IP (VIP)** vinculada.

Porque en esos casos el ECS **sí** debe reenviar paquetes que no son "suyos".

## Detalle importante (el que cae en examen)

> Source/Destination Check **solo se aplica a las NIC creadas junto con el ECS**. **No** se usa en NICs ya existentes.

## Analogía

Un portero que solo deja pasar cartas **con tu nombre**. Si quieres ser el **cartero del edificio** (SNAT) o atender el **teléfono compartido del piso** (VIP), tienes que decirle que deje pasar cartas ajenas → desactivarlo.
