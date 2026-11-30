---
tags:
  - HCIA-Cloud
  - compute
tipo: modulo
modulo: "02"
estado: en-curso
aliases:
  - Computing Cloud Services
  - Servicios de cómputo
---

# 02 — Computing Cloud Services

Volver a [[00 - Índice]].

## Definiciones base

- **Recurso de cómputo (compute resource):** cantidad **medible** de potencia de cálculo que se puede *solicitar, asignar y usar* para una actividad de cómputo. Los más comunes: **CPU y memoria**.
- **Servicio de cómputo en la nube (computing cloud service):** servicio o producto que **proporciona recursos de cómputo en la nube**.

> En una frase: recurso = la potencia; servicio = el producto que te la entrega.

## Los 8 servicios de la diapositiva

### Cómputo "de servidor"

- **ECS — Elastic Cloud Server**
  Servidor **virtual** (máquina virtual) sobre el que instalas tu sistema operativo. Es el servicio base de cómputo en Huawei Cloud. ⚡ Elástico: puedes cambiar CPU/RAM y escalar. → Nota detallada: [[02.1 - Elastic Cloud Server (ECS)]]

- **[[02.4 - Bare Metal Server (BMS)|BMS]] — Bare Metal Server**
  Servidor **físico dedicado**, sin hipervisor. Da el **rendimiento máximo y predecible** (sin virtualización). Para cargas muy exigentes: bases de datos grandes, HPC, SAP.

- **[[DeH - Dedicated Host|DeH]] — Dedicated Host**
  **Host físico entero y exclusivo** para ti, pero gestionado desde la nube. Aísla tus servidores de los de otros clientes. Útil por **compliance** o licencias.

- **[[CPH - Cloud Phone|CPH]] — Cloud Phone**
  **Teléfonos móviles Android en la nube**. Sirve para probar apps en muchos modelos, o para juegos/apps que corren en remoto.

### Gestión y escalado

- **[[02.3 - Auto Scaling (AS)|AS]] — Auto Scaling**
  **Escalado automático**: añade o quita instancias (ECS) según la demanda, siguiendo políticas (ej. si CPU > 70 % → añade una máquina).

- **[[02.2 - Image Management Service (IMS)|IMS]] — Image Management Service**
  **Imágenes**: plantillas de servidor (SO + software ya configurado) para crear ECS rápidamente y de forma idéntica. También se usan para backup/migración.

### Contenedores y serverless

- **[[02.5 - Cloud Container Engine (CCE)|CCE]] — Cloud Container Engine**
  **Kubernetes gestionado**. Orquesta **contenedores**: empaqueta tu app y la ejecuta de forma aislada y escalable.

- **FunctionGraph**
  **Serverless / FaaS**: subes solo una **función** (un trozo de código) y se ejecuta cuando ocurre un evento. **No gestionas servidores**; pagas solo por ejecución. (Aquí se ve lo que vimos en la capa PaaS.)

## Cómo distinguirlos de un vistazo
| Servicio | Qué te da | Analogía |
|---|---|---|
| ECS | Máquina virtual | Piso alquilado |
| BMS | Servidor físico | Casa entera, sin compartir |
| DeH | Host físico exclusivo | Edificio entero solo tuyo |
| AS | Escalado automático | Camareros que entran/salen según clientes |
| IMS | Imágenes de servidor | Molde para copiar servidores |
| CCE | Contenedores (K8s) | Muebles modulares que encajan en cualquier piso |
| CPH | Móvil Android remoto | Un móvil virtual en la nube |
| FunctionGraph | Funciones sin servidor | Llamas a un servicio y solo pagas la llamada |

![[02-01 - Computing cloud service.png]]

## ¿Son conceptos solo de Huawei?

**No.** Los conceptos son estándar de la industria; lo que es de marca es el **nombre**.

| Concepto | Huawei | AWS | Azure / GCP |
|---|---|---|---|
| Servidor virtual | ECS | EC2 | Virtual Machines / Compute Engine |
| Servidor físico | BMS | EC2 bare metal | Bare Metal (OCI) |
| Host exclusivo | DeH | Dedicated Host | Dedicated Host |
| Escalado automático | AS | Auto Scaling | VM Scale Sets / MIG |
| Imágenes | IMS | AMI | Images |
| Contenedores | CCE | EKS | AKS / GKE |
| Serverless | FunctionGraph | Lambda | Functions / Cloud Functions |
| Disco de bloque | EVS | EBS | Managed Disks |
| Teléfono en la nube | **CPH** | — | — (prácticamente solo Huawei) |

> Para el examen: memoriza los **nombres Huawei**. vCPU, imagen, volumen, escalado, hipervisor… son términos universales.

---

Anterior: [[01 - Cloud Computing Basics]] · Siguiente: [[02.1 - Elastic Cloud Server (ECS)]]
