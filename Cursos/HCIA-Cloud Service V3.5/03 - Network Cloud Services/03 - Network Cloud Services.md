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
| **EIP** | IP pública elástica con tipos Static, Dynamic y Preferred BGP. | [[03.2 - Elastic IP Address (EIP)]] |
| **ELB** | Balanceo L4/L7 (público o privado), listeners, health checks y algoritmos. | [[03.3 - Elastic Load Balance (ELB)]] |
| **NAT** | Traducción de direcciones (Public/Private, SNAT/DNAT) para compartir EIP hasta 20 Gbit/s. | [[03.5 - NAT Gateway (NAT)]] |
| **VPN** | Túnel cifrado sobre Internet entre datacenter local y VPC (nube híbrida). | [[03.4 - Virtual Private Network (VPN)]] |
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
