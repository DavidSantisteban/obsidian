---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - EIP
  - Elastic IP
  - IP elástica
---

# EIP — Elastic IP Address

Volver a [[00 - Conceptos y siglas]].

Aparece en [[03 - Network Cloud Services]] y [[02.1 - Elastic Cloud Server (ECS)]].

## Qué es

Una **dirección IP pública estática** que se compra como **recurso independiente** y se puede **vincular / desvincular** de otros recursos (ECS, BMS, ELB, NAT Gateway) cuando quieras.

> 🧠 Analogía: es como un **número de móvil que es tuyo**. Puedes cambiar de teléfono (de servidor) y el número sigue siendo el mismo. Una IP pública "normal" sería un número atado al teléfono: si cambias de móvil, lo pierdes.

![[03-07 - What is EIP.png|640]]

## Tipos de EIP: Static, Dynamic y Preferred BGP

El "BGP" del tipo de EIP no es un protocolo distinto: es **cómo Huawei anuncia y enruta esa IP pública** hacia Internet. Más operadores y mejores rutas = mejor disponibilidad y latencia.

![[03-08 - EIP types.png|640]]

| Tipo | Qué hace | Failover | Disponibilidad |
|---|---|---|---|
| **Static BGP** | Rutas configuradas a mano; si cambia la topología o el enlace, hay que reconfigurar. | Manual | 99 % |
| **Dynamic BGP** | Anuncia la IP por BGP a varios operadores y elige ruta según condiciones reales y políticas. | Automático | 99,95 % |
| **Preferred BGP** | Rutas premium de baja latencia y alta calidad, con interconexión de varias operadoras; enlace directo China continental–Hong Kong. | Automático | 99,95 % + mejor calidad |

- **99 %** ≈ 87,6 h de caída al año.
- **99,95 %** ≈ 4,4 h al año.

**Static BGP no significa que BGP sea estático.** BGP siempre es dinámico; el nombre comercial indica que la ruta se fija a mano y no hay conmutación automática entre operadores.

**Preferred BGP** no es otro protocolo: es un **nivel de servicio** con rutas optimizadas. Misma garantía que Dynamic BGP, pero menor latencia y mejor calidad.

→ Detalle del protocolo: [[BGP - Border Gateway Protocol]]

## Lo importante: "Elastic"

- La compras **aparte** del ECS → existe aunque no haya servidor.
- **Bind / unbind**: la quitas de un ECS y la pones en otro **en segundos**, conservando la misma IP.
- Si la desvinculas y **no la liberas**, se te sigue cobrando (es tuya).

## Diferencias clave

| | IP privada | IP pública asignada | **EIP** |
|---|---|---|---|
| Dónde vive | Subred de la VPC | Con la instancia | **Recurso propio** |
| Acceso a Internet | ❌ | ✅ | ✅ |
| ¿Se puede mover? | ❌ | ❌ (se pierde al borrar el ECS) | ✅ **bind/unbind** |
| Facturación | Incluida | Incluida | **Aparte** (ancho de banda o tráfico) |

## Cómo se factura

- Por **ancho de banda** (velocidad fija, ej. 10 Mbps) → precio fijo.
- Por **tráfico** (GB transferidos) → variable.
- Puede ser **bandwidth dedicado** o **bandwidth compartido (shared bandwidth)** entre varias EIP.

## EIP vs NAT Gateway (muy típico en examen)

| | **EIP** | **NAT Gateway** |
|---|---|---|
| Relación | **1:1** (una IP ↔ un recurso) | **1:N** (una IP ↔ muchos servidores) |
| Dirección | Entrada y salida | Sobre todo **salida** (los servidores no quedan expuestos) |
| Uso | Publicar un servidor web | Que muchos ECS naveguen/salgan a Internet sin IP pública |

> Regla: **¿quieres que te alcancen desde fuera?** → EIP. **¿solo quieres que salgan a Internet sin exponerse?** → NAT Gateway.

### Qué significa la regla en la práctica

Se refiere a **quién puede iniciar la conexión**:

- **EIP** = dirección pública **propia** del servidor → Internet puede **entrar** a él (web, SSH, API). Tráfico en ambos sentidos.
  ```
  Internet ──► EIP ──► ECS
  ```
- **NAT** = los ECS **no tienen IP pública** → salen a través del NAT, que traduce su IP. De fuera **no se puede iniciar** una conexión hacia ellos.
  ```
  ECS ──► NAT ──► Internet
  ```

**Analogía:** EIP = casa con dirección y timbre (cualquiera llama a tu puerta). NAT = edificio con un solo portero: los vecinos salen, pero desde fuera no entran a un piso concreto.

| | EIP | NAT |
|---|---|---|
| ¿Entra tráfico de fuera? | ✅ | ❌ |
| Coste | 1 IP por servidor | 1 IP para muchos |
| Seguridad | Servidor **expuesto** | Servidor **oculto** |
| Uso típico | Web pública, SSH, API | Servidores internos que solo descargan |

> Matiz: con reglas **DNAT** puedes publicar un puerto concreto a través del NAT, pero el uso general es **solo salida**.
