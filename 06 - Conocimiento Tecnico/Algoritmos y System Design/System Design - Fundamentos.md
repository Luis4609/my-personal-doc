---
tags: [conocimiento-tecnico, system-design]
---

# 🏗️ System Design — Fundamentos

> Acompaña la lectura de *System Design Interview* (Alex Xu) mencionada en [[Preparacion Entrevistas]]. Ventaja real: HUB (ver [[Trabajo]]) ya es un caso real de alto tráfico — úsalo como ejemplo estrella en vez de solo ejemplos de libro.

## Conceptos que aparecen en casi cualquier diseño

- **Escalado vertical vs horizontal**: más recursos a una máquina vs. más máquinas — horizontal es lo que permite escalar sin límite práctico, pero exige que el servicio sea *stateless* (o que el estado compartido viva en un almacén externo).
- **Load balancer**: reparte tráfico entre instancias; también hace health checks y saca instancias caídas de rotación.
- **Caching**: reduce carga en el almacén de datos y latencia — decisiones clave: qué cachear, TTL, estrategia de invalidación (write-through, write-back, cache-aside).
- **Particionado (sharding)**: dividir datos entre varios nodos por una clave — la elección de la clave de partición determina si hay "hot spots" (mismo problema que la partition key en [[AWS - Datos y Almacenamiento|DynamoDB]]).
- **Replicación**: copias de los datos para disponibilidad y lectura escalada — trade-off clásico entre consistencia fuerte y disponibilidad (teorema CAP).
- **Colas de mensajes / event-driven**: desacoplan productor y consumidor, absorben picos de carga — exactamente el rol de RabbitMQ/Kafka en [[02-arquitectura|HUB]].
- **CDN**: contenido estático cerca del usuario, reduce latencia y carga en el origen.
- **Rate limiting**: proteger un servicio de exceso de tráfico (propio o de terceros) — algoritmos comunes: token bucket, sliding window log/counter.

## Problemas clásicos de práctica

- **Rate limiter**: ¿dónde vive el contador (Redis compartido vs. en memoria por instancia)? ¿qué algoritmo (token bucket vs sliding window)?
- **URL shortener**: generación de IDs únicos (hash vs contador distribuido), lectura mucho más frecuente que escritura → cachear agresivamente.
- **Sistema de notificaciones**: fan-out de un evento a múltiples canales (push, email, SMS) — mismo patrón que [[AWS - Mensajeria|SNS fan-out]].
- **News feed**: push (precalcular el feed de cada usuario al publicar, rápido de leer, caro de escribir si hay usuarios con muchos seguidores) vs. pull (calcular al leer, más barato de escribir, más lento de leer) — o un híbrido.
- **Chat en tiempo real**: WebSockets vs. long polling, cómo se garantiza el orden y la entrega de mensajes.

## HUB como ejemplo real (tu ventaja)

HUB ya ilustra varios de estos conceptos con un caso real y con matices que no salen en el libro:

- **Event-driven con dos generaciones conviviendo** (RabbitMQ legacy + Kafka/REST actual) → ver [[ADR-0003-mensajeria-rabbit-kafka]].
- **Persistencia políglota** (Mongo + SQL, cada dato en el almacén adecuado a su patrón de acceso) → ver [[ADR-0002-persistencia-poliglota]].
- **Separación de concerns en el dato** (audit vs operacional vs replay vs observabilidad) es prácticamente un caso de estudio de libro de texto, ya analizado en detalle en [[ADR - Rediseno Arquitectura Datos Facturacion]].
- **Anti-corrupción / adapter pattern** hacia N proveedores externos → ver [[03-patrones-diseno]].

En una entrevista, poder decir "en mi trabajo actual nos enfrentamos exactamente a esto, y la decisión fue X por Y" pesa mucho más que un ejemplo de libro memorizado.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[Trabajo]] · [[02-arquitectura]]
