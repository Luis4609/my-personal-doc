---
tags: [trabajo, documentacion-tecnica, hub, stack]
---

# 04 — Stack tecnológico

| Capa | Tecnología | Uso en HUB |
|---|---|---|
| Lenguaje | **Java 21** | Records, pattern matching, virtual threads disponibles |
| Framework | **Spring Boot** | `[ASUNCIÓN]` Spring AMQP, Spring Kafka, Spring Data Mongo/JPA, Spring Web |
| BBDD documental | **MongoDB** | Auditoría + configuración (confirmado) |
| BBDD relacional | **PostgreSQL** | Peticiones "vivas" / en proceso (confirmado) |
| Mensajería | **RabbitMQ** | Entrada EDI V1 + encolamiento interno (V1 y V2) |
| Streaming | **Kafka** | Entrada EDI V2 |
| API | **REST** (+ **SOAP** hacia proveedores externos) | Entrada EDI V2 · integración con proveedores en SOAP/REST, SYNC/ASYNC × ACTIVE/PASIVE |
| Storage | **Azure Blob Storage** | Peticiones que superan 16 MB (límite de Mongo); a futuro también auditoría (confirmado, pendiente ADR) |
| Jobs / scheduling | **CRON jobs** | Reintentos de peticiones según código de respuesta del proveedor (confirmado) |

## Java 21 — features aprovechables en HUB

- **Records + sealed interfaces**: modelar `EdiDocument` como `sealed interface EdiDocument permits EdiV1, EdiV2` habilita `switch` con pattern matching exhaustivo — alternativa moderna al Visitor (ver ADR-0001).
- **Virtual threads**: útiles para las llamadas bloqueantes a proveedores externos (I/O bound) sin pools enormes.
- **Pattern matching for switch**: simplifica dispatching por tipo/versión.

## RabbitMQ vs Kafka en este contexto

| | RabbitMQ | Kafka |
|---|---|---|
| Modelo | Cola (mensaje se consume y desaparece) | Log (eventos retenidos, re-lecturables) |
| Encaja para | Trabajo interno, routing complejo, DLQ nativa | Ingesta de eventos EDI V2, replay, throughput |
| En HUB | EDI V1 + colas internas | EDI V2 |

## Pendiente de confirmar

- ORM/driver usado con PostgreSQL (¿JPA/Hibernate, jOOQ, JDBC directo?).
- Versiones de Spring Boot y librerías de resiliencia (Resilience4j, etc.) — sigue sin confirmar si hay Circuit Breaker además de los reintentos por Job/CRON (ver [[03-patrones-diseno]]).
- Cloud/plataforma de despliegue (¿AKS/Kubernetes? Azure, por el uso de Blob Storage).
- Observabilidad: logs, métricas, tracing.
- Motor/librería usada para los Jobs CRON (¿Quartz, Spring Scheduler, algo externo?).

Relacionado: [[03-patrones-diseno]] · [[Java - Concurrencia]] · [[MongoDB - Cuando Usarlo]] · [[SQL - Indices y Transacciones]]
