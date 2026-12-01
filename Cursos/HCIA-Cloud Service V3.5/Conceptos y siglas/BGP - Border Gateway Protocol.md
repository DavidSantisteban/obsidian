---
tags:
  - HCIA-Cloud
  - conceptos
  - network
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - BGP
  - Border Gateway Protocol
  - Protocolo de puerta de enlace fronteriza
---

# BGP — Border Gateway Protocol

Volver a [[00 - Conceptos y siglas]].

## Qué es

Protocolo de **enrutamiento entre sistemas autónomos (AS)**. Es el que decide por qué camino entra y sale el tráfico de Internet.

- **No transporta datos**: intercambia **rutas** (prefijos IP) entre routers de borde.
- Es un protocolo **path-vector**: además de la distancia, lleva la lista de AS por los que pasa una ruta.
- Funciona sobre **TCP/179**.
- **eBGP**: entre AS distintos (por ejemplo, Huawei y un operador).
- **iBGP**: dentro del mismo AS.

> 🧠 Analogía: BGP es el **mapa de carreteras de Internet**. Los routers de borde son las rotondas que indican por dónde seguir; BGP reparte ese mapa entre todos.

## Cómo elige la ruta

No elige simplemente “la más corta”. Usa **atributos y políticas**:

| Atributo | Qué indica |
|---|---|
| **AS_PATH** | Lista de AS por los que pasa la ruta. Más corta suele preferirse. También evita bucles. |
| **NEXT_HOP** | Siguiente salto para llegar al prefijo. |
| **LOCAL_PREF** | Preferencia local dentro del AS. El valor más alto gana. |
| **MED** | Métrica que un AS sugiere a otro para entrar por un enlace concreto. |
| **ORIGIN** | Cómo se originó la ruta: IGP, EGP o incompleta. |
| **COMMUNITY** | Etiquetas para aplicar políticas entre operadores. |

**Idea clave:** BGP enruta por **política**, no por velocidad. El operador decide qué camino anunciar y cuál preferir.

## Por qué aparece en las EIP

Una EIP es una IP pública. Para que sea accesible desde Internet, Huawei la **anuncia por BGP** a sus operadores. El “tipo de BGP” de la EIP describe cómo se hace ese anuncio:

| Tipo de EIP | Qué hace | Failover | Disponibilidad |
|---|---|---|---|
| **Static BGP** | Ruta fijada a mano, normalmente un solo enlace. Si cambia la topología, hay que reconfigurar. | Manual | 99 % |
| **Dynamic BGP** | Anuncia la IP a varios operadores y conmuta solo si un enlace falla. Elige la mejor ruta según el estado real y las políticas. | Automático | 99,95 % |
| **Preferred BGP** | Rutas premium de baja latencia y alta calidad, con interconexión de varias operadoras; enlace directo China continental–Hong Kong. | Automático | 99,95 % + mejor calidad |

- **99 %** ≈ 87,6 horas de caída al año.
- **99,95 %** ≈ 4,4 horas al año.

**Ojo con el nombre:** “Static BGP” no significa que el protocolo BGP sea estático. BGP siempre es dinámico; lo que se fija a mano es la ruta. “Preferred BGP” tampoco es otro protocolo: es un **nivel de servicio** con mejores rutas.

## BGP vs protocolos interiores

| | BGP | OSPF / IS-IS |
|---|---|---|
| Ámbito | Entre **AS** (Internet) | Dentro de un **AS** |
| Objetivo | Conectar redes de distintos operadores | Enrutar dentro de una empresa |
| Métrica | Políticas y atributos | Coste, ancho de banda |
| Escala | Millones de prefijos | Red interna |

## En el curso

Aparece en [[EIP - Elastic IP Address]], al explicar los tipos **Static BGP**, **Dynamic BGP** y **Preferred BGP**.

## Ideas para el examen

- **BGP = protocolo de Internet entre operadores**, sobre TCP/179.
- **AS_PATH** evita bucles y suele decidir la ruta más corta.
- **Dynamic BGP** conmuta solo; **Static BGP** exige intervención manual.
- **Preferred BGP** mejora latencia y calidad, no la disponibilidad base.
- EIP con BGP = IP pública anunciada a uno o varios operadores.
