---
tags: [conocimiento-tecnico, aws, dva-c02, serverless]
---

# ☁️ AWS — Compute y Serverless (Lambda, API Gateway, ECS)

## Lambda

- **Modelo**: ejecución de código sin gestionar servidores, facturado por invocación + duración (ms) + memoria asignada. La CPU escala proporcionalmente a la memoria configurada (128 MB – 10 GB).
- **Cold start**: la primera invocación (o tras escalar) inicializa el entorno de ejecución — importante para APIs con latencia crítica. Mitigación: **Provisioned Concurrency** (mantiene entornos calientes, con coste fijo) o runtimes más ligeros.
- **Triggers habituales**: API Gateway (síncrono), S3/DynamoDB Streams/SQS/SNS/EventBridge (asíncrono o basado en eventos).
- **Concurrencia**: límite de cuenta (soft limit, ampliable); **reserved concurrency** garantiza capacidad a una función (y limita cuánto puede escalar); sin reserva, funciones compiten por el pool de la cuenta.
- **Capas (Layers)**: código/dependencias compartidas entre funciones sin duplicar el paquete de despliegue.
- **Idempotencia**: con triggers at-least-once (SQS, streams) la función puede ejecutarse más de una vez para el mismo evento — diseñar el handler para que reprocesar no duplique efectos (relevante también en [[03-patrones-diseno|HUB]], mismo problema con Rabbit/Kafka).
- **Límites clave para el examen**: timeout máx. 15 min, `/tmp` efímero 512 MB–10 GB configurable, tamaño de payload síncrono 6 MB / asíncrono 256 KB.

## API Gateway

- **REST API vs HTTP API**: HTTP API es más barata y rápida pero con menos features (sin request validation avanzada, sin API keys/usage plans nativos en todas las versiones). REST API es la opción "completa" (WAF, caching, request/response transformation).
- **Integraciones**: Lambda proxy (pasa el request completo, la función parsea), Lambda no-proxy (mapping templates VTL), HTTP directo a otro backend, o integración con otros servicios AWS.
- **Auth**: IAM, Cognito User Pools, o Lambda Authorizer (custom, token o request-based) — clave para exámenes: saber cuándo usar cada uno.
- **Throttling**: límites por cuenta/API/stage/método vía usage plans + API keys.
- **Stages y despliegues**: canary releases (traffic shifting entre versiones) útil para despliegues graduales.

## ECS (Elastic Container Service)

- **Fargate vs EC2 launch type**: Fargate = serverless para contenedores (AWS gestiona el host), EC2 = tú gestionas las instancias del cluster (más control, potencialmente más barato a escala, soporta GPU/instancias especiales).
- **Task Definition**: plantilla (imagen, CPU/memoria, variables de entorno, roles IAM) — un *task* es una instancia en ejecución de esa definición.
- **Service**: mantiene N tasks corriendo, se integra con un Load Balancer (ALB típicamente) para distribuir tráfico y hacer rolling deployments.
- **Cuándo ECS/Fargate en vez de Lambda**: procesos de larga duración (>15 min), necesidad de control fino del entorno, cargas con estado o que requieren coste más predecible a alto volumen sostenido.

## Preguntas típicas de examen

- ¿Cuándo Provisioned Concurrency vs Reserved Concurrency? (rendimiento vs. garantía de capacidad — no son lo mismo)
- ¿Qué pasa si Lambda falla al procesar un evento de SQS? → visibility timeout, reintentos, y eventualmente DLQ si está configurada.
- ¿REST API o HTTP API para un caso dado? → coste/latencia vs. features.

Relacionado: [[Conocimiento Tecnico]] · [[Certificacion AWS Developer]] · [[AWS - Mensajeria]] · [[03-patrones-diseno]]
