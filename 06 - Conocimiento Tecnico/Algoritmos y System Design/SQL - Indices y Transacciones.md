---
tags: [conocimiento-tecnico, sql, bases-de-datos]
---

# 🗄️ SQL — Índices, Planes de Ejecución y Transacciones

> Punto débil declarado en [[Preparacion Entrevistas]].

## Índices

- Un índice (típicamente **B-Tree**) evita recorrer toda la tabla para buscar por una columna — a costa de espacio extra y de ralentizar los `INSERT`/`UPDATE`/`DELETE` (hay que mantener el índice actualizado).
- **Índice compuesto**: el orden de las columnas importa — un índice `(a, b)` sirve para filtrar por `a` solo, o por `a` y `b`, pero **no** eficientemente por `b` solo (regla del prefijo izquierdo).
- **Cardinalidad**: indexar columnas con muchos valores distintos (ej. email) es mucho más rentable que columnas con pocos (ej. un booleano) — el motor puede descartar poco con baja cardinalidad.
- **Covering index**: si el índice ya contiene todas las columnas que pide la query, el motor no necesita ir a la tabla — mejora notable de rendimiento.

## Planes de ejecución (`EXPLAIN`)

- Antes de optimizar una query lenta, mirar el plan: si dice **full table scan** cuando esperabas un uso de índice, o hay un JOIN sin índice en la clave de unión, ahí está el problema.
- Señales típicas a vigilar: escaneos completos en tablas grandes, joins con muchas filas antes de filtrar, ausencia de índice en columnas del `WHERE`/`ORDER BY`/`JOIN`.

## Transacciones — propiedades ACID

- **Atomicidad**: todo o nada.
- **Consistencia**: la transacción lleva la BBDD de un estado válido a otro (respeta constraints).
- **Aislamiento**: transacciones concurrentes no se interfieren de forma inesperada (ver niveles abajo).
- **Durabilidad**: una vez confirmada (`COMMIT`), sobrevive a un fallo.

## Niveles de aislamiento y qué previenen

| Nivel | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | Posible | Posible | Posible |
| Read Committed | Evitado | Posible | Posible |
| Repeatable Read | Evitado | Evitado | Posible (MySQL/InnoDB lo evita también, por implementación) |
| Serializable | Evitado | Evitado | Evitado |

- **Dirty read**: leer datos de una transacción que aún no ha hecho commit (y podría hacer rollback).
- **Non-repeatable read**: leer la misma fila dos veces en la misma transacción y obtener valores distintos porque otra transacción la modificó y confirmó entre medias.
- **Phantom read**: repetir la misma consulta con `WHERE` y obtener un conjunto de filas distinto porque otra transacción insertó/borró filas que cumplen la condición.
- Trade-off general: más aislamiento = más seguridad, más contención (locks, menos concurrencia real).

## Conexión con Spring

Los niveles de aislamiento se configuran directamente en `@Transactional(isolation = ...)` — ver [[Spring - Beans, Transacciones y AOP]] para cómo Spring gestiona esto con proxies AOP y por qué falla si te auto-invocas.

## Relación con el trabajo

La decisión de usar SQL específicamente para "estado transaccional y trazabilidad" en HUB (frente a Mongo para los documentos EDI) es justo el motivo por el que estas propiedades ACID importan ahí — ver [[ADR-0002-persistencia-poliglota]].

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[Spring - Beans, Transacciones y AOP]] · [[MongoDB - Cuando Usarlo]]
