---
tags: [conocimiento-tecnico, aws, dva-c02, mensajeria]
---

# ☁️ AWS — Mensajería (SQS y SNS)

## SQS (Simple Queue Service)

- **Modelo**: cola de mensajes punto-a-punto — un mensaje lo consume (y borra) un solo consumidor. Equivalente conceptual a RabbitMQ en [[04-stack-tecnologico|el stack de HUB]].
- **Standard vs FIFO**:
  - **Standard**: throughput prácticamente ilimitado, **at-least-once delivery**, no garantiza orden.
  - **FIFO**: orden garantizado dentro de un *message group*, exactly-once processing (deduplicación por 5 min), throughput limitado (hasta 3000 msg/s con batching).
- **Visibility timeout**: tiempo en que un mensaje "en proceso" queda oculto a otros consumidores; si el consumidor no lo borra a tiempo, vuelve a estar visible (posible reprocesado → de nuevo, **idempotencia** es responsabilidad del consumidor).
- **Dead Letter Queue (DLQ)**: tras N intentos fallidos (`maxReceiveCount`), el mensaje se mueve a una cola aparte para inspección manual — directamente relacionado con la mejora #4 pendiente en [[05-mejoras-y-dudas|HUB]].
- **Long polling**: esperar hasta que haya mensajes (o timeout) en vez de hacer polling constante — reduce coste y latencia de respuesta vacía.

## SNS (Simple Notification Service)

- **Modelo**: pub/sub — un mensaje publicado en un topic se entrega a **todos** los suscriptores (SQS, Lambda, email, SMS, HTTP endpoint...).
- **Fan-out pattern**: SNS → múltiples colas SQS suscritas = cada consumidor procesa el mismo evento de forma independiente y desacoplada. Patrón estándar para "un evento, muchos interesados" (equivalente a publicar en un topic Kafka con varios grupos de consumidores).
- **Filtrado de mensajes**: subscription filter policies — un suscriptor puede recibir solo el subconjunto de mensajes que le interesa según atributos, sin lógica adicional en el publicador.

## SQS vs SNS vs Kafka/EventBridge — cuándo cada uno

| Necesidad | Servicio |
|---|---|
| Un consumidor procesa cada mensaje una vez (work queue) | SQS |
| Varios consumidores independientes reaccionan al mismo evento | SNS (fan-out) o EventBridge |
| Retención larga y replay de eventos históricos | Kafka / Kinesis (no SQS/SNS, que no retienen tras consumo) |
| Reglas de enrutado complejas por contenido del evento, multi-servicio AWS | EventBridge |

Esta misma decisión (cola vs log de eventos) es la que ya se tomó en HUB entre RabbitMQ y Kafka — ver [[ADR-0003-mensajeria-rabbit-kafka]] — y la que propone generalizar [[ADR - Rediseno Arquitectura Datos Facturacion]] con un event bus compartido para toda la plataforma.

Relacionado: [[Conocimiento Tecnico]] · [[Certificacion AWS Developer]] · [[ADR-0003-mensajeria-rabbit-kafka]] · [[System Design - Fundamentos]]
