---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - VPC
  - Virtual Private Cloud
  - Red privada virtual
---

# VPC — Virtual Private Cloud

Volver a [[00 - Conceptos y siglas]].

## Qué es

Una **red virtual aislada lógicamente**. Es tu propio "centro de datos" de red dentro de la nube: tú decides el espacio de direcciones, las subredes y quién puede entrar.

Dentro de una VPC puedes:

- Crear **subredes**
- Configurar **route tables** (tablas de rutas)
- Asignar **EIP**
- Controlar el acceso con **security groups** y **network ACLs**

> 🧠 Analogía: la VPC es el **edificio**, las subredes son las **plantas**, los security groups son los **porteros de cada puerta**.

## Puntos clave

- Aislamiento **lógico**: tu red no se mezcla con la de otros clientes.
- Vive en **una región**; dentro puede haber subredes en **varias AZ**.
- Rangos privados típicos: `192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`.

## VPC vs Security Group vs Network ACL

| | Alcance | Estado |
|---|---|---|
| **VPC** | Contenedor de toda la red | — |
| **Subnet** | Rango de IP dentro de la VPC | — |
| **Security Group** | A nivel de **instancia** | **Stateful** (recuerda conexiones) |
| **Network ACL** | A nivel de **subred** | **Stateless** |
