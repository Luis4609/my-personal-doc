---
tags: [trabajo, documentacion-tecnica, hub, arquitectura]
---

# 02 — Arquitectura (diagramas)

Diagramas en Mermaid. Los elementos `[ASUNCIÓN]` están pendientes de validar.

## 2.1 Contexto (C4 nivel 1)

```mermaid
flowchart LR
    subgraph BILLE["Plataforma BILLE (Inditex — facturación)"]
        ZERO[ZERO<br/>ASUNCIÓN]
        SHIFT[SHIFT<br/>ASUNCIÓN]
        CORE[CORE<br/>ASUNCIÓN]
        DOC[DOC<br/>ASUNCIÓN]
        HUB[HUB<br/>construcción request +<br/>integración proveedores]
        OUTPUT[OUTPUT<br/>ASUNCIÓN]
    end

    subgraph Proveedores externos
        P1[Proveedor A — SOAP/REST]
        P2[Proveedor B — SOAP/REST]
        PN[Proveedor N... — 4 modos:<br/>SYNC/ASYNC x ACTIVE/PASIVE]
    end

    subgraph Administraciones
        H1[Hacienda país 1]
        H2[Hacienda país 2]
    end

    ZERO & SHIFT & CORE & DOC -. "ASUNCIÓN: alguno genera el EDI<br/>(V1 RabbitMQ / V2 Kafka+REST)" .-> HUB
    HUB --> P1 & P2 & PN
    P1 --> H1
    P2 --> H2
    HUB -. "ASUNCIÓN: quién consume la salida" .-> OUTPUT
```

> `[ASUNCIÓN]` en ZERO/SHIFT/CORE/DOC/OUTPUT: se confirmó el nombre de la plataforma (BILLE) y sus 6 microservicios, pero no el rol de cada uno ni quién produce el EDI / consume la salida de HUB — ver [[01-vision-general]].

## 2.2 Componentes de HUB (C4 nivel 2/3)

```mermaid
flowchart TB
    subgraph Entradas
        RMQ_IN[Consumer RabbitMQ<br/>EDI V1]
        KAF_IN[Consumer Kafka<br/>EDI V2]
        REST_IN[API REST<br/>EDI V2]
    end

    subgraph Core
        VIS[Visitor<br/>EdiV1Visitor / EdiV2Visitor]
        BLD[Builder de request<br/>por proveedor]
        Q_INT[Encolamiento interno<br/>RabbitMQ]
    end

    subgraph Salidas
        ADP[Adaptadores / clientes<br/>por proveedor externo]
    end

    subgraph Persistencia
        MONGO[(MongoDB<br/>auditoría + configuración)]
        SQL[(PostgreSQL<br/>peticiones "vivas" / en proceso)]
        BLOB[(Azure Blob Storage<br/>peticiones >16MB<br/>futuro: auditoría)]
    end

    RMQ_IN & KAF_IN & REST_IN --> VIS
    VIS --> BLD --> Q_INT --> ADP
    Core -. lee/escribe .-> MONGO & SQL & BLOB
    ADP --> EXT[Proveedores externos]
```

## 2.3 Flujo EDI V1

```mermaid
sequenceDiagram
    participant UP as Upstream (BILLE)
    participant R as RabbitMQ (EDI V1)
    participant HUB as HUB
    participant PG as PostgreSQL (vivas)
    participant Q as Rabbit interno
    participant PROV as Proveedor externo

    UP->>R: publica EDI V1
    R->>HUB: consume mensaje
    HUB->>HUB: EdiV1 accept(visitor)
    HUB->>PG: persiste petición "viva"
    HUB->>Q: encola trabajo interno
    Q->>HUB: consume
    HUB->>HUB: construye request formato proveedor<br/>(SOAP/REST, SYNC/ASYNC × ACTIVE/PASIVE)
    HUB->>PROV: envía request
    PROV-->>HUB: respuesta (código pactado)
    HUB->>HUB: decide: OK / KO / manual / reintentar
    HUB->>PG: actualiza estado (o borra si ya es final)
```

## 2.4 Flujo EDI V2

```mermaid
sequenceDiagram
    participant UP as Upstream (BILLE)
    participant K as Kafka (EDI V2)
    participant API as REST API (EDI V2)
    participant HUB as HUB
    participant PG as PostgreSQL (vivas)
    participant Q as Rabbit interno
    participant PROV as Proveedor externo

    alt vía Kafka
        UP->>K: publica EDI V2
        K->>HUB: consume evento
    else vía REST
        UP->>API: POST EDI V2
        API->>HUB: procesa
    end
    HUB->>HUB: EdiV2 accept(visitor)
    HUB->>PG: persiste petición "viva"
    HUB->>Q: encola trabajo interno
    Q->>HUB: consume
    HUB->>PROV: request en formato proveedor
    PROV-->>HUB: respuesta (código pactado)
    HUB->>HUB: decide: OK / KO / manual / reintentar
    HUB->>PG: actualiza estado (o borra si ya es final)
```

## 2.5 Flujo de decisión sobre la respuesta del proveedor

```mermaid
flowchart TD
    R[Respuesta recibida<br/>del proveedor] --> C{Código pactado<br/>= ?}
    C -->|OK| FIN[Estado final OK<br/>sale de "vivas" en PostgreSQL]
    C -->|KO definitivo| FIN2[Estado final KO<br/>sale de "vivas" en PostgreSQL]
    C -->|Reintentable| JOB[Job CRON<br/>reintento programado]
    C -->|No hay respuesta<br/>en plazo esperado| JOB
    C -->|Ambiguo / sin código pactado| MAN[Cola de revisión manual]
    JOB -->|máx. intentos superado| DLQ[DLQ]
    JOB --> R2[Reintenta envío] --> R
    MAN --> OP[Operador decide]
```

> Diagrama basado en la descripción funcional confirmada en [[01-vision-general]] — pendiente de validar contra el código real: ¿el "máx. intentos" y el intervalo del CRON son configurables? ¿DLQ y cola de revisión manual son el mismo mecanismo o dos independientes?

## Pendiente de diagramar

- Rol exacto de ZERO, SHIFT, CORE, DOC y OUTPUT dentro de BILLE, y quién produce/consume el EDI de HUB.
- Detalle de las 4 combinaciones SYNC/ASYNC × ACTIVE/PASIVE por proveedor (¿varía el diagrama de flujo entre ellas?).
- Estructura del futuro traslado de auditoría de Mongo a Blob Storage (pendiente el ADR).
- Esquema real de las colecciones Mongo (auditoría/configuración) y tablas PostgreSQL (peticiones vivas).

Relacionado: [[01-vision-general]] · [[03-patrones-diseno]] · [[System Design - Fundamentos]]
