---
tags: [conocimiento-tecnico, aws, dva-c02, dynamodb, s3]
---

# ☁️ AWS — Datos y Almacenamiento (DynamoDB, S3)

## DynamoDB

- **Modelo**: base de datos NoSQL clave-valor/documento, totalmente gestionada, con latencia de milisegundos de un dígito a cualquier escala.
- **Claves**: **partition key** (hash, determina en qué partición física vive el ítem) opcionalmente combinada con **sort key** (rango dentro de la partición). Diseñar bien la partition key es la decisión más importante — evitar "hot partitions" (una clave concentrando todo el tráfico).
- **Capacidad**: modo **On-Demand** (paga por request, escala solo) vs **Provisioned** (RCU/WCU fijas, más barato a tráfico predecible, puede usar Auto Scaling).
- **Índices secundarios**:
  - **GSI (Global Secondary Index)**: partition/sort key distintas a la tabla base, capacidad propia, consistencia solo eventual.
  - **LSI (Local Secondary Index)**: misma partition key que la tabla, distinta sort key, debe crearse al crear la tabla, soporta consistencia fuerte.
- **Consistencia**: lecturas eventualmente consistentes por defecto (más baratas); **strongly consistent reads** disponibles (más coste, no válidas contra réplicas de otra región).
- **DynamoDB Streams**: log de cambios (create/update/delete) consumible por Lambda — patrón habitual para triggers reactivos o replicación a otro almacén.
- **TTL**: borrado automático de ítems expirados, gratuito, útil para datos temporales (ver el problema de TTL uniforme discutido en [[ADR - Rediseno Arquitectura Datos Facturacion]] — mismo concepto, aplicado ahí a MongoDB).
- **Transacciones**: `TransactWriteItems`/`TransactGetItems` para operaciones ACID sobre varios ítems/tablas.

## S3

- **Modelo**: almacenamiento de objetos, prácticamente ilimitado, 11 nueves de durabilidad.
- **Storage classes**: Standard → Standard-IA → One Zone-IA → Glacier Instant/Flexible/Deep Archive. Cuanto más fría la clase, más barato el almacenamiento y más caro/lento el acceso — mismo principio de tiering que se propone para el audit log en [[ADR - Rediseno Arquitectura Datos Facturacion]].
- **Lifecycle policies**: transición automática entre clases y expiración, por prefijo/tag.
- **Versioning**: mantiene versiones anteriores de un objeto — necesario para MFA Delete y para proteger contra borrados/sobrescrituras accidentales.
- **Consistencia**: fuerte consistencia read-after-write para todas las operaciones (PUT, GET, LIST) desde 2020 — ya no hay "eventual consistency" que recordar como excepción.
- **Seguridad**: bucket policies (a nivel de bucket, JSON, puede dar acceso cross-account) vs ACLs (más granular por objeto, legacy, evitar salvo caso concreto) vs IAM policies (a nivel de usuario/rol). **Bloqueo público por defecto** desde 2023 — hay que desactivarlo explícitamente si se necesita acceso público.
- **Presigned URLs**: acceso temporal y firmado a un objeto privado sin exponer credenciales — patrón típico para subir/descargar ficheros desde un cliente sin pasar por el backend.
- **Eventos S3**: notificaciones (a Lambda, SQS, SNS) en creación/borrado de objetos — base de arquitecturas event-driven de procesamiento de ficheros.

## Cuándo cada uno

- Datos estructurados con acceso por clave y alta concurrencia de lecturas/escrituras pequeñas → **DynamoDB**.
- Ficheros grandes, binarios, o payloads que no necesitan consultarse por campos internos → **S3** (exactamente el patrón recomendado para `EdiBackup` en [[ADR - Rediseno Arquitectura Datos Facturacion]]: payload en S3 + puntero/metadatos en la base de datos).

Relacionado: [[Conocimiento Tecnico]] · [[Certificacion AWS Developer]] · [[MongoDB - Cuando Usarlo]] · [[ADR-0002-persistencia-poliglota]]
