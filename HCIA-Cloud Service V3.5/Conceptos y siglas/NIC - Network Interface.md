---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - NIC
  - Interfaz de red
---

# NIC — Network Interface (tarjeta de red virtual)

Volver a [[00 - Conceptos y siglas]].

## Qué es

Una **tarjeta de red virtual**. Se crea por separado y se **conecta (attach)** a un ECS para tener configuraciones de red **flexibles y de alta disponibilidad**.

## Puntos clave

- Un ECS puede tener **varias NICs** (límite según el sabor).
- Una NIC tiene su **IP privada** (de la subred) y opcionalmente una **EIP**.
- Se pueden **mover** entre ECS → útil para HA: si cae un servidor, mueves la NIC y la IP al de respaldo.
- Al crear el ECS se crea automáticamente **una NIC principal**.

## En el asistente de creación

`Add NIC` → añade una NIC extra en el momento de crear el ECS. *"NICs you can add: 1"* = cuántas más admite ese sabor.
