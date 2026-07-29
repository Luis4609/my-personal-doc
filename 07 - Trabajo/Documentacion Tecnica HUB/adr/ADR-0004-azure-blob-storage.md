---
tags: [trabajo, adr, hub, storage, azure]
---

# ADR-0004 — Azure Blob Storage para ficheros

- Estado: Aceptada (borrador — Luis solo ha confirmado que se usa; uso concreto `[ASUNCIÓN]`)
- Fecha: 2026-07-10

## Contexto

En e-invoicing es habitual manejar ficheros grandes/binarios: XML firmados (XAdES), PDFs de factura, acuses de recibo de hacienda, evidencias para auditoría con retención legal de años. Estos artefactos no encajan bien ni en Mongo (límite 16 MB/documento, coste) ni en SQL (BLOBs pesados).

## Decisión

Usar **Azure Blob Storage** como almacén de ficheros; en BBDD se guarda la **referencia** (URI/container/blob) y los metadatos.

## Alternativas consideradas

| Alternativa | Pros | Contras |
|---|---|---|
| GridFS (Mongo) | Sin servicio extra | Coste y rendimiento peores; sin tiers ni políticas de retención nativas |
| BLOBs en SQL | Transaccional con el estado | Infla la BBDD, backups pesados |
| **Azure Blob** ✅ | Barato, tiers (hot/cool/archive), lifecycle policies, immutability para retención legal, SAS para acceso temporal | Consistencia BBDD↔blob a gestionar; dependencia de Azure |

## Consecuencias

- (+) Retención legal barata (mover a cool/archive lo antiguo); inmutabilidad WORM si auditoría lo exige.
- (−) Otro punto de dual write: fichero subido pero referencia no persistida (o viceversa) → definir orden y limpieza de huérfanos.
- (−) Acoplamiento a Azure (aceptable si la plataforma ya es Azure).

## Por confirmar (Luis)

- Qué ficheros exactos se guardan y en qué punto del flujo.
- Estructura de containers y convención de nombres.
- Políticas de lifecycle/retención e inmutabilidad configuradas.
- Autenticación: Managed Identity vs connection string / SAS.

Relacionado: [[ADR - Indice]] · [[ADR - Rediseno Arquitectura Datos Facturacion]] (mismo patrón aplicado a EdiBackup)
