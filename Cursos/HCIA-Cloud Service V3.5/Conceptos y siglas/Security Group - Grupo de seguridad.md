---
tags:
  - HCIA-Cloud
  - conceptos
  - network
  - security
tipo: concepto
modulo: ""
estado: en-curso
aliases:
  - Security Group
  - SG
  - Grupo de seguridad
---

# Security Group — Grupo de seguridad

Volver a [[00 - Conceptos y siglas]].

## Qué es

Un **firewall lógico** que controla el tráfico de **entrada (inbound)** y **salida (outbound)** de los ECS que tiene dentro.

- Se aplica a nivel de **instancia** (no de subred).
- Es **stateful**: si permites la salida, la respuesta vuelve sola sin regla extra.
- Lo que **no** está permitido, se **deniega** (deny por defecto).

## En el asistente de creación de ECS

- Se **elige un security group existente** o se crea uno al vuelo (`Create Security Group`).
- Se pueden añadir **reglas** ahí mismo (`Security Group Rules`).
- El texto del curso avisa: *"Ensure that the selected security group allows access to port 22 (SSH), 3389 (RDP), and ICMP"* → si no abres esos puertos, **no podrás entrar** al servidor.

## Puertos que siempre aparecen

| Puerto | Protocolo | Para qué |
|---|---|---|
| **22** | TCP | SSH (Linux) |
| **3389** | TCP | RDP (Windows) |
| **ICMP** | — | `ping` (comprobar que responde) |
| 80 / 443 | TCP | Web HTTP / HTTPS |

## Security Group vs Network ACL

| | Security Group | Network ACL |
|---|---|---|
| Nivel | Instancia | Subred |
| Estado | **Stateful** | Stateless |
| Reglas | Solo *allow* | *Allow* y *deny* |
