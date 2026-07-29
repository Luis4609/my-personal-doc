---
tags: [trabajo, adr, hub, persistencia, mongodb, sql]
---

# ADR-0002 — Persistencia políglota: MongoDB + SQL

- Estado: Aceptada (decisión existente, racional `[ASUNCIÓN]` — validar reparto real)
- Fecha: 2026-07-10

## Contexto

HUB maneja dos tipos de datos con necesidades distintas:

1. **Documentos EDI / payloads**: estructura variable por versión (V1/V2), por país y por proveedor; anidados y grandes.
2. **Estado y trazabilidad**: ciclo de vida de cada factura, consultas transaccionales, integridad, auditoría fiscal.

## Decisión

Persistencia políglota: **MongoDB** para los documentos con esquema flexible y **SQL** para el estado transaccional/relacional.

## Alternativas consideradas

| Alternativa                 | Pros                             | Contras                                                                              |
| --------------------------- | -------------------------------- | ------------------------------------------------------------------------------------ |
| Solo SQL (JSON en columnas) | Una sola BBDD, transacciones     | Esquema EDI variable incómodo; JSONB consulta peor a escala documental               |
| Solo Mongo                  | Un solo almacén, esquema natural | Transacciones/joins limitados para estado y reporting; menos habitual para auditoría |
| **Mongo + SQL** ✅           | Cada dato en el motor adecuado   | Dos almacenes: dual write, consistencia entre ambos, más operación                   |

## Consecuencias

- (+) Modelo natural para el EDI; consultas de estado fiables en SQL.
- (−) **Riesgo de dual write**: escribir en Mongo y SQL (y encolar) sin transacción distribuida → definir orden de escritura, idempotencia y reconciliación. Relacionado: Outbox pattern (05-mejoras #2).
- (−) Doble coste operativo (backups, monitorización, migraciones).

## Por confirmar

- Qué colecciones/tablas existen y quién es la fuente de verdad de cada dato.
- Si hay datos duplicados entre ambas y cómo se reconcilian.

Relacionado: [[ADR - Indice]] · [[MongoDB - Cuando Usarlo]] · [[SQL - Indices y Transacciones]] · [[ADR - Rediseno Arquitectura Datos Facturacion]]
