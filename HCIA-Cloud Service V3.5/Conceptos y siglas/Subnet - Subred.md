---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - Subnet
  - Subred
---

# Subnet — Subred

Volver a [[00 - Conceptos y siglas]].

## Qué es

Una **subdivisión lógica de la VPC**. Cada subred es un **bloque CIDR único** con un rango de direcciones IP.

- **CIDR**: notación `IP/prefijo`. El prefijo dice cuántos bits son fijos y, por tanto, **cuántas IPs** entran.
- Cada subred pertenece a **una AZ concreta**.

## Ejemplo

```
VPC:      192.168.0.0/16    →  65.536 IPs
Subnet A: 192.168.1.0/24    →  256 IPs  (AZ 1)
Subnet B: 192.168.2.0/24    →  256 IPs  (AZ 2)
```

## Atajo de cálculo

| Prefijo | IPs totales | IPs usables* |
|---|---|---|
| /24 | 256 | ≈ 251 |
| /25 | 128 | ≈ 123 |
| /26 | 64 | ≈ 59 |
| /16 | 65.536 | ≈ 65.531 |

\*Huawei reserva algunas IPs por subred (gateway, DHCP, etc.).

> 💡 Regla: **más grande el número del prefijo → menos IPs**. `/24` = 256, `/25` = 128 (la mitad).
