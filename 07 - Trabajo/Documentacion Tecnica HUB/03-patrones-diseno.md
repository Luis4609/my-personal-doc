---
tags: [trabajo, documentacion-tecnica, hub, patrones-diseno]
---

# 03 — Patrones de diseño

## Confirmados en HUB

### Visitor (EDI V1 / V2)

- **Problema**: dos versiones del documento EDI con estructuras distintas deben pasar por las mismas operaciones (validar, persistir, construir request...) sin llenar el código de `if (v1) ... else (v2)`.
- **Solución**: cada versión implementa `accept(Visitor v)`; cada operación es un visitor con `visit(EdiV1)` y `visit(EdiV2)` (double dispatch).
- **Ventaja**: añadir una operación nueva = un visitor nuevo, sin tocar los modelos EDI.
- **Coste**: añadir una versión nueva (EDI V3) obliga a tocar todos los visitors. Visitor optimiza para "muchas operaciones, pocas versiones".
- Detalle y trade-offs: [ADR-0001](adr/ADR-0001-patron-visitor-edi.md).

```mermaid
classDiagram
    class EdiDocument {
        <<interface>>
        +accept(EdiVisitor)
    }
    class EdiV1
    class EdiV2
    class EdiVisitor {
        <<interface>>
        +visit(EdiV1)
        +visit(EdiV2)
    }
    class RequestBuilderVisitor
    class ValidationVisitor
    EdiDocument <|.. EdiV1
    EdiDocument <|.. EdiV2
    EdiVisitor <|.. RequestBuilderVisitor
    EdiVisitor <|.. ValidationVisitor
    EdiDocument ..> EdiVisitor : accept(v)
```

### Idempotencia por id del servicio integrador

- **Problema**: Rabbit/Kafka entregan at-least-once → riesgo de procesar/enviar la misma petición de fiscalización más de una vez.
- **Solución confirmada**: el id que envía el servicio de BILLE que solicita la fiscalización se usa como clave de idempotencia — no es una clave de negocio derivada del documento, sino el id que ya trae la petición entrante.
- Relacionado con la propuesta de idempotencia por clave de negocio que se seguía barajando como mejora — confirmar si el id externo cubre todos los casos o si hace falta reforzarlo (ver [[05-mejoras-y-dudas]]).

### Reintentos programados (Job + CRON) + DLQ

- **Problema**: una respuesta del proveedor puede no llegar, llegar tarde, o venir con un código que indica "reintentable".
- **Solución confirmada**: un **Job con CRON** revisa periódicamente el estado de las peticiones y dispara reintentos según el "código de tercero" recibido. Si se supera el máximo de intentos, el mensaje va a **DLQ**. Ver diagrama de flujo en [[02-arquitectura]] (2.5).
- Pendiente de detalle: ¿el intervalo del CRON es fijo o hay backoff progresivo? ¿Hay un límite de intentos configurable por proveedor?

### Máquina de estados implícita — códigos de tercero → acción

- **Problema**: el ciclo de vida de una petición (recibida → enviada → OK/KO/manual/reintento) necesita una decisión clara y consistente ante cada respuesta.
- **Solución confirmada**: existe una tabla/catálogo de **códigos pactados con cada proveedor**, cada uno mapeado a una acción (OK, KO, revisión manual, reintentar). Es, en la práctica, una máquina de estados — aunque no está necesariamente implementada como tal explícitamente en el código (ver candidato "Saga / máquina de estados" más abajo).
- Pendiente: ¿este catálogo vive en BBDD, en configuración versionada, o hardcoded en el código?

## Patrones implícitos en la arquitectura (probablemente presentes)

`[ASUNCIÓN]` — validar con el código real:

- **Adapter / Anti-Corruption Layer**: un cliente por proveedor externo que traduce el modelo interno al formato del proveedor — reforzado por la confirmación de que hay múltiples protocolos (SOAP/REST) y 4 combinaciones SYNC/ASYNC × ACTIVE/PASIVE, lo que hace más necesario aislar cada proveedor detrás de un adaptador común.
- **Strategy / Factory**: selección del builder/cliente según proveedor o país en runtime.
- **Producer–Consumer**: encolamiento interno con Rabbit desacopla recepción de envío.
- **Ports & Adapters (hexagonal)**: entradas (Rabbit/Kafka/REST) y salidas (proveedores, BBDD) como adaptadores alrededor del dominio.

## Patrones candidatos / a discutir

- **Outbox pattern**: si se escribe en BBDD y se publica en cola en la misma operación, garantiza consistencia (evita "guardado pero no enviado"). Sigue sin confirmar si existe.
- **Circuit Breaker + Retry con backoff** (Resilience4j): los reintentos ya existen (Job + CRON, confirmado arriba), pero no está confirmado si hay Circuit Breaker específicamente para cortar llamadas a un proveedor caído en vez de solo reintentar.
- **Saga / máquina de estados explícita**: ya existe una versión implícita vía el catálogo de códigos de tercero → acción (confirmado arriba). Sigue siendo candidato convertirla en una state machine explícita en código (más trazable que un catálogo de códigos disperso).

## Glosario

- **EDI**: Electronic Document Issuing — documento interno que representa la factura a emitir.
- **CTC**: Continuous Transaction Controls — modelo de reporte fiscal en (casi) tiempo real.
- **Proxy fiscal**: proveedor externo homologado que envía las facturas a la hacienda del país.

Relacionado: [[02-arquitectura]] · [[adr/ADR-0001-patron-visitor-edi|ADR-0001]] · [[04-stack-tecnologico]]
