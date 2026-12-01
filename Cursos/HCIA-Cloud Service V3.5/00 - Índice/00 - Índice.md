---
tags:
  - HCIA-Cloud
  - índice
tipo: indice
modulo: ""
estado: en-curso
aliases:
  - HCIA
  - Índice HCIA
---

# HCIA-Cloud Service V3.5 — Índice

Apuntes resumidos del curso. Punto de entrada único del vault: todo cuelga de aquí.

> [!info] Convención
> **Cada módulo en su propia carpeta**, con la nota principal dentro (`01 - Cloud Computing Basics/01 - Cloud Computing Basics.md`).
> **Detalles** de un módulo: `NN.M - Título.md` en la misma carpeta.
> **Conceptos y siglas sueltos** (EIP, VPC, AZ…) van a `Conceptos y siglas/` como `SIGLA - Nombre completo.md`.
> **Capturas** en `Capturas/` como `<módulo>-<n> - <título>.png`.
> **Plantillas** en `Plantillas/`: módulo, detalle, concepto y duda.
> **Estructura oficial** en [[00 - Temario]]. No se crea nota por cada sección: solo cuando hay duda.
> Propiedades comunes: `tipo`, `modulo`, `estado` (`pendiente`, `en-curso`, `repasado`), `aliases`.

## Módulos

Solo se enlazan módulos con notas. La estructura oficial completa está en [[00 - Temario]].

| # | Nota | Contenido | Estado |
|---|---|---|---|
| 01 | [[01 - Cloud Computing Basics]] | Computación distribuida, MapReduce, IaaS/PaaS/SaaS y capas | en-curso |
| 02 | [[02 - Computing Cloud Services]] | Recursos de cómputo: ECS, BMS, DeH, CPH, AS, IMS, CCE, FunctionGraph | en-curso |
| 02.1 | [[02.1 - Elastic Cloud Server (ECS)]] | Qué es un ECS, piezas, ventajas, especificaciones y red | en-curso |
| 02.2 | [[02.2 - Image Management Service (IMS)]] | Ciclo de vida de imágenes, tipos y escenarios: migración y despliegue | en-curso |
| 02.3 | [[02.3 - Auto Scaling (AS)]] | Escalado automático: AS group, configuraciones, políticas y escenario web | en-curso |
| 02.4 | [[02.4 - Bare Metal Server (BMS)]] | Servidor físico dedicado y comparación BMS / ECS / servidor tradicional | en-curso |
| 02.5 | [[02.5 - Cloud Container Engine (CCE)]] | Contenedores, Docker, Kubernetes y auto scaling de CCE | en-curso |
| 03 | [[03 - Network Cloud Services]] | Servicios de red: VPC, EIP, ELB y NAT | en-curso |
| 03.1 | [[03.1 - Virtual Private Cloud (VPC)]] | Qué es una VPC, componentes, route tables y escenario web | en-curso |
| 03.2 | [[03.2 - Elastic IP Address (EIP)]] | IP pública elástica, tipos de BGP y comparación con NAT | en-curso |
| 03.3 | [[03.3 - Elastic Load Balance (ELB)]] | Arquitectura ELB, público/privado, listeners L4/L7, health check y algoritmos | en-curso |
| 03.4 | [[03.4 - Virtual Private Network (VPN)]] | Túnel cifrado on-premises ↔ VPC, VPN gateway, customer gateway y nube híbrida | en-curso |
| 03.5 | [[03.5 - NAT Gateway (NAT)]] | Public/Private NAT, SNAT vs DNAT, arquitectura 20 Gbit/s y escenarios | en-curso |

> Las secciones sin nota no se crean de antemano. Aparecen en el temario como referencia y se convierten en nota solo cuando hay una duda.

## Panel de repaso

![[HCIA.base#Módulos]]

Mapa visual del temario: [[Mapa HCIA.canvas]].

## Conceptos y siglas

Glosario completo: [[00 - Conceptos y siglas]].

## Dudas

Ver [[Dudas y aclaraciones]].
