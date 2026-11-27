---
tags:
  - HCIA-Cloud
  - dudas
tipo: dudas
modulo: ""
estado: en-curso
aliases:
  - Dudas
  - Aclaraciones
---

# Dudas y aclaraciones

Volver a [[00 - Índice]].

Registro de conceptos que costaron más, con la explicación que los aclaró.

---

## MapReduce / Modo de programación
**Módulo:** [[01 - Cloud Computing Basics]]
**Duda:** ¿Qué es "programming mode", para qué sirve, qué es MapReduce y qué es un modelo de programación distribuido?
**Aclaración:** "Modo de programación" = la forma en que escribes los programas. La nube usa muchas máquinas (computación distribuida), así que el código también debe repartirse: eso es un modelo de programación distribuido, y sirve para que la plataforma reparta el trabajo sola sin que tú programes la distribución. MapReduce es el modelo concreto: escribes solo `Map` (procesar cada trozo) y `Reduce` (sumar los resultados). Además de decirte cómo programar, decide qué máquina hace cada tarea (scheduling).

## Capas del cloud público (IaaS / PaaS / SaaS + O&M, Operación, Seguridad)
**Módulo:** [[01 - Cloud Computing Basics]]
**Duda:** Qué significan IaaS, PaaS y SaaS, y qué son las capas de O&M, Operación y Seguridad.
**Aclaración:** Hay **capas verticales** (qué te dan, según cuánto gestionas tú): **IaaS** = recursos en bruto (cómputo, almacenamiento, red); **PaaS** = plataforma lista encima del IaaS (contenedores, microservicios), solo subes tu código; **SaaS** = aplicación terminada que solo usas. Y **capas horizontales** (cómo se mantiene vivo el servicio, atraviesan las tres anteriores): **O&M** = salud técnica (permisos, monitorización de rendimiento y estado, alertas, alta disponibilidad); **Operación** = negocio (órdenes de trabajo, pedidos, facturación, costes); **Seguridad** = requisitos a nivel de sistema, plataforma, O&M y red. ⚠️ O&M ≠ Operación: técnico vs económico.

<!-- Formato de cada entrada:

## <Concepto>
**Módulo:** nota del módulo
**Duda:** ...
**Aclaración:** ...

-->
