---
tags: [trabajo, documentacion-tecnica, hub, deuda-tecnica]
---

# 05 — Posibles mejoras y preguntas abiertas

Backlog vivo. Se irá refinando según Luis aporte detalle del código real.

## Mejoras candidatas

| # | Tema | Por qué | Estado | Prioridad orientativa |
|---|---|---|---|---|
| 1 | Idempotencia en consumo (Rabbit/Kafka) | At-least-once → riesgo de enviar factura duplicada a hacienda | ✅ **Implementado** — por id del servicio integrador. Pendiente confirmar si cubre el 100% de los casos | Alta |
| 2 | Outbox pattern entre BBDD y colas | Evitar inconsistencia "persistido pero no encolado" (dual write) | Sigue siendo candidato — no confirmado | Alta |
| 3 | Circuit breaker + retry con backoff hacia proveedores | Proveedores externos caen; evitar cascadas y saturación | ⚠️ **Parcial** — reintentos existen (Job + CRON), Circuit Breaker específico sin confirmar | Alta |
| 4 | DLQ + herramienta de reprocesado | Mensajes venenosos y recuperación operativa | ✅ **Implementado** — DLQ existe tras superar el máximo de reintentos | Media |
| 5 | Máquina de estados explícita del documento | Trazabilidad del ciclo de vida de la factura | ⚠️ **Parcial** — existe una versión implícita (catálogo códigos de tercero → acción), no una state machine explícita en código | Media |
| 6 | Virtual threads (Java 21) en llamadas a proveedores | Mejor uso de recursos en I/O bloqueante | Sin confirmar | Media |
| 7 | Evaluar sealed + pattern matching vs Visitor | Menos boilerplate si las operaciones crecen poco | Sin confirmar | Baja (refactor) |
| 8 | Plan de deprecación EDI V1 | Coste de mantener doble camino (Rabbit vs Kafka/REST) | Sin confirmar | Estratégica |
| 9 | Traslado de auditoría de Mongo a Blob Storage | Ya se está planteando un ADR propio para esto | 🔵 **En planificación** (confirmado que se hará, falta el ADR) | Alta |

## Preguntas abiertas

### Negocio / plataforma
- ¿Qué hace exactamente cada microservicio de BILLE (ZERO, SHIFT, CORE, DOC, OUTPUT)? ¿Cuál produce el EDI que llega a HUB y cuál consume la salida?
- ¿Cuántos proveedores externos y países hay hoy? ¿Roadmap de nuevos países?
- ¿SLAs con las haciendas (tiempo máximo de emisión)?

### Técnicas
- ¿El catálogo de "códigos de tercero → acción" vive en BBDD, configuración versionada, o hardcoded?
- ¿El Job de reintentos (CRON) tiene intervalo fijo o backoff progresivo? ¿Límite de intentos configurable por proveedor?
- ¿Qué guardará exactamente la futura auditoría en Blob Storage? ¿Sustituye a la de Mongo o la complementa?
- ¿ORM/driver usado con PostgreSQL?
- ¿Cómo se versiona el contrato REST de EDI V2?
- ¿Observabilidad: qué stack (Prometheus/Grafana, ELK, App Insights...)?
- ¿Hay Circuit Breaker (Resilience4j u otro) además de los reintentos programados?

## Registro de sesiones

- **2026-07-10**: creación inicial. Contexto: HUB, EDI V1/V2, Visitor, Mongo+SQL, Rabbit/Kafka/REST, Java 21 + Spring Boot, Azure Blob Storage (pendiente detalle).
- **2026-07-21**: Luis confirmó datos clave en [[01-vision-general]]: protocolos con proveedores (SOAP/REST, 4 modos SYNC/ASYNC × ACTIVE/PASIVE), gestión de respuesta de hacienda (códigos pactados → OK/KO/manual/reintento), reparto real de BBDD (PostgreSQL = peticiones vivas, Mongo = auditoría + configuración, Blob = >16MB y futura auditoría), mecanismo de reintentos (Job + CRON), DLQ existente, idempotencia por id del servicio integrador, y nombre/composición de la plataforma (BILLE: ZERO, SHIFT, CORE, DOC, HUB, OUTPUT). Actualizados 01-04 y reclasificadas las mejoras #1 y #4 como implementadas.

Relacionado: [[README]] · [[ADR - Rediseno Arquitectura Datos Facturacion]]
