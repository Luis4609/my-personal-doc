---
tags: [trabajo, adr, hub, mensajeria, kafka, rabbitmq]
---

# ADR-0003 — Mensajería: RabbitMQ (EDI V1 + interno) y Kafka/REST (EDI V2)

- Estado: Aceptada (decisión existente, racional reconstruido)
- Fecha: 2026-07-10

## Contexto

- EDI V1 (legacy) llega por **RabbitMQ**.
- EDI V2 llega por **Kafka** y también por **REST**.
- HUB usa **RabbitMQ para encolamiento interno** en ambos flujos (desacoplar recepción del envío a proveedores).

## Decisión

Mantener Rabbit para V1 e interno; adoptar Kafka (+REST síncrono) como canal de entrada de V2.

## Racional

| Canal | Por qué encaja |
|---|---|
| Rabbit (V1) | Herencia del diseño original; colas con ack, DLQ nativa, routing flexible |
| Kafka (V2) | Log de eventos: retención y **replay** (reprocesar facturas), throughput, particionado por clave (p. ej. país/sociedad) para orden |
| REST (V2) | Casos síncronos: emisión bajo demanda, reintentos manuales, integraciones que no publican eventos `[ASUNCIÓN]` |
| Rabbit interno | Work queues clásicas: reparto entre workers, reintento por mensaje, DLQ; no se necesita retención de log dentro del servicio |

## Consecuencias

- (+) Cada tecnología en su punto fuerte; migración V1→V2 sin big bang.
- (−) **Tres tecnologías de entrada** conviviendo: más superficie operativa y de conocimiento.
- (−) Semánticas de entrega distintas (at-least-once en ambos) → la **idempotencia debe resolverse en HUB**, no en el broker.
- (−) Doble camino V1/V2 hasta deprecar V1 (coste de mantenimiento; ver 05-mejoras #8).

## Por confirmar

- Estrategia de particionado y claves en Kafka (¿garantiza orden por factura/sociedad?).
- Configuración de DLQ/reintentos en Rabbit (interno y V1).
- Si REST V2 y Kafka V2 convergen en el mismo pipeline interno.

Relacionado: [[ADR - Indice]] · [[ADR - Rediseno Arquitectura Datos Facturacion]] (usa Kafka como bus de eventos objetivo)
