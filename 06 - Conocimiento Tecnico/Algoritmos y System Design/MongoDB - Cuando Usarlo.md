---
tags: [conocimiento-tecnico, mongodb, bases-de-datos]
---

# 🍃 MongoDB — Cuándo Usarlo (índices, agregaciones)

> Punto débil declarado en [[Preparacion Entrevistas]] ("MongoDB: cuándo sí/no, índices, agregaciones").

## Cuándo encaja MongoDB

- **Esquema variable o evolutivo**: documentos con estructura distinta entre sí (ej. distintas versiones de un mismo tipo de dato — el caso exacto de EDI V1/V2 en HUB).
- **Datos naturalmente anidados**: evitar joins costosos cuando la mayoría de lecturas necesitan el documento completo con sus sub-estructuras.
- **Escritura y lectura de alto volumen** con acceso principalmente por clave o por campos indexados, sin necesidad de transacciones complejas multi-documento constantes.

## Cuándo NO encaja (o encaja peor que una alternativa)

- **Relaciones complejas con integridad referencial fuerte** entre entidades → SQL con foreign keys es más natural y seguro.
- **Reporting/analítica con agregaciones pesadas y ad-hoc** sobre grandes volúmenes → un almacén columnar o un motor de queries analíticas (ej. BigQuery/Athena) rinde mucho mejor.
- **Documentos muy grandes o binarios** (multi-MB) → infla el working set en memoria (WiredTiger cache) y sale más caro que un almacén de objetos (S3/Blob Storage) — este es exactamente el diagnóstico central de [[ADR - Rediseno Arquitectura Datos Facturacion]] sobre `EdiBackup`.
- **Datos con retención legal larga e inmutabilidad estricta** (auditoría/compliance) → un TTL index no distingue "esto puede borrarse" de "esto debe conservarse 7 años" — de nuevo, ver el mismo ADR.

## Índices en MongoDB

- Igual que en SQL, sin índice adecuado una query hace **collection scan** completo.
- **Índice compuesto**: mismo principio de prefijo izquierdo que en SQL — `{a: 1, b: 1}` sirve para filtrar por `a`, o por `a` y `b`, no eficientemente por `b` solo.
- **TTL index**: borra documentos automáticamente pasado un tiempo — cómodo, pero **una sola política de TTL por colección**; si una colección mezcla datos con necesidades de retención distintas, el TTL no puede servir a todos a la vez (el problema exacto documentado en el ADR de rediseño de datos).

## Agregaciones (`aggregation pipeline`)

- Secuencia de etapas (`$match`, `$group`, `$sort`, `$project`, `$lookup`...) que transforman documentos — el equivalente MongoDB a `WHERE`/`GROUP BY`/`JOIN` en SQL, pero expresado como pipeline en vez de una única sentencia declarativa.
- `$lookup` permite un "join" a otra colección, pero **no está pensado para ser el patrón principal de acceso** — si necesitas joins constantes y complejos, es una señal de que quizá el modelo relacional encaja mejor para esos datos.

## El patrón real que ya conoces del trabajo

HUB usa **persistencia políglota** precisamente porque distintos datos tienen distintas necesidades (ver [[ADR-0002-persistencia-poliglota]]), y el ADR de rediseño de arquitectura de datos ([[ADR - Rediseno Arquitectura Datos Facturacion]]) es un caso de estudio completo de qué pasa cuando se mete de más en Mongo "porque ya está ahí" en vez de elegir el almacén por el patrón de acceso real.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[SQL - Indices y Transacciones]] · [[AWS - Datos y Almacenamiento]]
