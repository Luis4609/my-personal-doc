---
tags: [trabajo, documentacion-tecnica, hub, inditex]
---

# 01 — Visión general

## Contexto de negocio

- Empresa: **Inditex**. Proyecto: **facturación** de la compañía.
- Requisito clave: cumplimiento fiscal por país (e-invoicing / CTC — Continuous Transaction Controls). No se integra directamente con cada hacienda: se usan **proveedores externos que actúan de proxy** contra la administración tributaria de cada país.

## HUB — responsabilidad

Microservicio del que Luis es responsable. Funciones:

1. Recibir el documento **EDI** (Electronic Document Issuing) desde el resto de la plataforma.
2. **Construir la request** en el formato que exige cada proveedor externo.
3. **Integrarse con los proveedores externos** (envío, y previsiblemente gestión de respuestas/estados).

En términos de patrones de integración, HUB actúa como **capa anticorrupción (ACL) + adaptador de salida**: aísla al resto de la plataforma de los formatos y protocolos de N proveedores.

## Versiones de EDI

| | EDI V1 | EDI V2 |
|---|---|---|
| Entrada | RabbitMQ | Kafka + REST |
| Estado | Legacy (conviven ambas) | Actual |

- Se usa el **patrón Visitor** para procesar ambas versiones con una lógica común (ver [03-patrones-diseno.md](03-patrones-diseno.md) y [ADR-0001](adr/ADR-0001-patron-visitor-edi.md)).
- RabbitMQ se usa además para **encolamiento interno** en ambas versiones.

## Almacenamiento

- **PostgreSQL (SQL)**: datos de las peticiones **"vivas"** — lo que está en proceso y todavía no tiene un estado final OK/KO.
- **MongoDB**: datos de **auditoría** y datos de **configuración**.
- **Azure Blob Storage**: peticiones recibidas que superan el tamaño procesable por Mongo (**16 MB**). A futuro, también se plantea mover ahí la auditoría (pendiente un ADR con la propuesta — ver [[05-mejoras-y-dudas]]).

## Integración con proveedores externos

- Protocolos: **SOAP y REST**.
- Modos de integración: se combinan dos ejes — **SYNC / ASYNC** y **ACTIVE / PASIVE** (ACTIVE: HUB pide activamente el resultado de la fiscalización; PASIVE: HUB espera a que el proveedor envíe la respuesta) — dando lugar a **4 combinaciones posibles** según el proveedor.
- Los códigos de respuesta están **pactados con cada proveedor** (código + mensaje + significado funcional), y en base a ellos HUB decide automáticamente: **OK**, **KO**, dejar para **revisión manual**, o **reintentar**.

## Resiliencia: reintentos, DLQ e idempotencia

- **Reintentos**: gestionados con **Jobs programados (CRON)** que revisan el estado de la petición, combinados con un sistema de **"códigos de tercero"** (acciones a ejecutar según la respuesta concreta del proveedor externo).
- **DLQ**: existe y está en uso.
- **Idempotencia**: se gestiona por el **id que envía el servicio integrador** (el servicio de la plataforma que quiere fiscalizar con los proveedores externos a través de HUB).

## Plataforma BILLE — microservicios

La plataforma se llama **BILLE** y, además de HUB, la componen:

| Servicio | Rol |
|---|---|
| ZERO | `[ASUNCIÓN]` — pendiente de detalle |
| SHIFT | `[ASUNCIÓN]` — pendiente de detalle |
| CORE | `[ASUNCIÓN]` — pendiente de detalle |
| DOC | `[ASUNCIÓN]` — pendiente de detalle |
| **HUB** | Construcción de request + integración con proveedores externos (este documento) |
| OUTPUT | `[ASUNCIÓN]` — pendiente de detalle |

## Preguntas abiertas (para completar la doc)

- ¿Qué hace cada uno de ZERO, SHIFT, CORE, DOC y OUTPUT? ¿Cuál produce el EDI que llega a HUB y quién consume la salida de HUB?
- ¿Qué guardará exactamente la futura auditoría en Blob Storage — sustituye a la de Mongo o la complementa? (pendiente el ADR mencionado arriba)
- ¿Cómo se define y mantiene el catálogo de "códigos de tercero" → acción (OK/KO/manual/reintento)? ¿Es configuración versionada, tabla en BBDD, hardcoded?
- ¿Cada cuánto corren los Jobs de reintento (CRON)? ¿Hay backoff progresivo o intervalo fijo?

Relacionado: [[README]] · [[02-arquitectura]] · [[ADR - Rediseno Arquitectura Datos Facturacion]]
