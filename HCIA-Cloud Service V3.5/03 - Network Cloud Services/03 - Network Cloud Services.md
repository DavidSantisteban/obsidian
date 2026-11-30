---
tags:
  - HCIA-Cloud
  - network
tipo: modulo
modulo: "03"
estado: en-curso
aliases:
  - Network Cloud Services
  - Servicios de red
  - Red en la nube
---

# 03 — Network Cloud Services

Volver a [[00 - Índice]]. · Anterior: [[02 - Computing Cloud Services]]

## Idea clave

En la nube no compras cables ni switches: **defines la red por software**. La VPC es el contenedor; dentro viven subredes, rutas, firewalls e IPs. Los servicios de red conectan esa red privada con Internet, con otras redes y con los usuarios.

## Servicios del módulo

| Servicio | Qué hace | Nota |
|---|---|---|
| **VPC** | Red privada aislada donde viven ECS, BMS, CCE y bases de datos. | [[03.1 - Virtual Private Cloud (VPC)]] |
| **EIP** | IP pública elástica que se enlaza y desenlaza de una instancia. | [[EIP - Elastic IP Address]] |
| **ELB** | Reparte el tráfico entre varios servidores. | [[ELB - Elastic Load Balance]] |
| **NAT** | Salida a Internet para muchas instancias con una sola IP pública. | [[NAT - NAT Gateway]] |
| **VPN** | Túnel cifrado entre tu red local y la VPC. | *(sin nota)* |
| **Otros** | DNS, Direct Connect, VPC peering, etc. | *(sin nota)* |

## Cómo encajan

```
Internet
   │  EIP / NAT / ELB
   ▼
VPC  (CIDR 192.168.0.0/16)
├── Subnet AZ 1 → ECS, BMS, CCE
└── Subnet AZ 2 → ECS, BMS, CCE
```

- **VPC** aporta el aislamiento lógico.
- **Subnet** parte el rango de IP y se ancla a una **AZ**.
- **Route table** decide por dónde sale cada paquete.
- **Security group** y **Network ACL** filtran.
- **EIP / NAT / ELB** dan entrada o salida a Internet.

## Relación con otros módulos

- [[02.1 - Elastic Cloud Server (ECS)|ECS]] y [[02.4 - Bare Metal Server (BMS)|BMS]] necesitan una VPC y una subred para tener red.
- [[02.5 - Cloud Container Engine (CCE)|CCE]] despliega sus nodos dentro de una VPC.
- Las **subredes** se reparten entre AZ para alta disponibilidad.

---

Anterior: [[02 - Computing Cloud Services]] · Siguiente: [[03.1 - Virtual Private Cloud (VPC)]]
