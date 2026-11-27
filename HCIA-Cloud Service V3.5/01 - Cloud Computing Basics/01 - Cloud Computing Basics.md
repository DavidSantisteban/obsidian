---
tags:
  - HCIA-Cloud
  - cloud-basics
tipo: modulo
modulo: "01"
estado: en-curso
aliases:
  - Cloud Computing Basics
  - Fundamentos de cloud
---

# Cloud Computing Basics

Volver a [[00 - Índice]].

## 1. Primero: ¿qué es "computación distribuida"?

Una sola máquina tiene un límite de potencia. Si tienes 1 TB de datos, procesarlos en un PC tarda muchísimo.

**Computación distribuida** = repartir un trabajo grande entre **muchas máquinas que trabajan a la vez** (en paralelo) y luego juntar los resultados.

⚠️ El problema: si el trabajo está repartido en 50 máquinas, ¿quién decide qué trozo va a cada una? ¿Qué pasa si una se cae? Programar eso a mano es un infierno.

## 2. ¿Qué es un "modo de programación"?

**"Modo de programación" = la forma en la que escribes tus programas** (la estructura/estilo del código). No es una herramienta, no es un lenguaje: es *cómo* organizas el código.

Cadena de razonamiento del curso:

1. La nube usa **muchas máquinas** → el trabajo está **distribuido**.
2. Si el trabajo está distribuido, el **programa también tiene que estarlo**.
3. Por eso hace falta un **modo de programación distribuido**.
4. La nube elige uno concreto: **MapReduce**.

**¿Para qué sirve un modo de programación distribuido?** Para que tú escribas el código *como si fuera simple* y la plataforma se encargue sola de repartirlo entre las máquinas, coordinar y unir resultados. Tú no programas la distribución: la plataforma lo hace.

## 3. ¿Qué es MapReduce?

Es el modelo que usa la nube para procesar **grandes volúmenes de datos en paralelo**. Te da solo **dos piezas** y tú rellenas **dos funciones**:

### Ejemplo: contar cuántas veces aparece cada palabra en 100 libros

- **`Map`** → reparto los libros entre 100 máquinas. Cada máquina lee **su** libro y produce pares `(palabra, 1)`.
  - `(hola, 1) (mundo, 1) (hola, 1)`
- **`Reduce`** → se juntan los resultados de todas las máquinas y se **suman** los `1` de cada palabra.
  - `hola → 2`, `mundo → 1`

Nadie procesa los 100 libros solo: el trabajo se divide y luego se agrega. Eso es MapReduce.

![[01-01 - Programming mode (MapReduce).png]]

## 4. ¿Por qué el texto dice "modelo de programación Y de scheduling"?

Porque hace **dos trabajos distintos a la vez**:

| Papel | Qué hace |
|---|---|
| **Modelo de programación** | Te dice **cómo escribir** el código (solo `Map` y `Reduce`). |
| **Modelo de scheduling** | Decide **qué máquina ejecuta cada tarea y en qué orden**. |

---

## 5. Las capas del cloud público: IaaS, PaaS, SaaS + O&M, Operación, Seguridad

El esquema mezcla **dos tipos de capas** — esto es la clave para no liarse:

- **Verticales (qué te dan):** IaaS → PaaS → SaaS. Dependen de **cuánto gestionas tú** y cuánto el proveedor.
- **Horizontales (cómo se mantiene vivo):** O&M, Operación y Seguridad. **Atraviesan** las tres anteriores: existen siempre, ya sea un servicio IaaS, PaaS o SaaS.

### IaaS — Infraestructura como Servicio

Te dan los **recursos en bruto**: cómputo, almacenamiento y red. Tú construyes todo lo de arriba (sistema operativo, middleware, aplicación).

*Ejemplos Huawei:* ECS, EVS, VPC.

### PaaS — Plataforma como Servicio

Te dan la **plataforma lista** encima del IaaS: contenedores y herramientas para desarrollar microservicios. Es una **plataforma abierta**: tú solo subes tu código y la plataforma lo ejecuta.

*Ejemplos Huawei:* CCE (contenedores), RDS (base de datos gestionada).

### SaaS — Software como Servicio

Te dan la **aplicación terminada**, por escenario de uso. Tú no instalas ni configuras nada: solo la usas.

*Ejemplos:* correo, CRM, WeLink. (El proveedor gestiona todo.)

**Quién gestiona qué:**

| | IaaS | PaaS | SaaS |
|---|---|---|---|
| Gestiona el proveedor | Hardware y red | HW + SO + plataforma | **Todo** |
| Gestionas tú | SO, middleware, app | Solo **tu código** | **Nada** |
| Ej. Huawei | ECS, EVS, VPC | CCE, RDS | WeLink |

### O&M (Operación y Mantenimiento) — la salud técnica

Se encarga de que el servicio **funcione bien**:

- Control de permisos, monitorización del rendimiento, monitorización del estado y **alertas de fallos**.
- Tiene dos orientaciones:
  - **Para el usuario:** puede gestionar y operar sus propios recursos.
  - **Para la plataforma:** el equipo de *assurance* garantiza alta disponibilidad, alta fiabilidad y seguridad.

### Operación (Operation) — el negocio

Se encarga de lo **comercial y económico**:

- Usuarios envían órdenes de trabajo, pedidos y **facturación**.
- Se analizan costes y tendencias de uso del servicio.
- El equipo de operación procesa esas órdenes y gestiona los ingresos de la nube.

> [!warning] O&M ≠ Operación
> **O&M** = salud técnica (¿funciona?). **Operación** = negocio (¿cuánto cuesta, cuánto se factura?). En inglés se parecen mucho y es un error clásico.

### Seguridad

Debe cumplir requisitos en **4 niveles**: seguridad de **sistema**, de **plataforma**, de **O&M** y de **red** → para proteger los datos y la propiedad del usuario **y** del proveedor del servicio.

![[01-02 - Cloud service layers (IaaS PaaS SaaS).png]]

---

Anterior: — · Siguiente: [[02 - Computing Cloud Services]]
