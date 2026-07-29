---
tags: [conocimiento-tecnico, java, concurrencia]
---

# ☕ Java — Concurrencia

> Tema marcado como punto débil declarado en [[Preparacion Entrevistas]] (sección 4). Objetivo: poder explicarlo en voz alta sin dudar.

## Threads y Executors

- Crear threads a mano (`new Thread()`) no escala — el patrón estándar es un **Executor** (`ExecutorService`) que gestiona un pool de threads reutilizables.
- Tipos comunes: `newFixedThreadPool(n)` (pool de tamaño fijo), `newCachedThreadPool()` (crece/decrece según demanda, cuidado con picos), `newVirtualThreadPerTaskExecutor()` (Java 21 — un virtual thread por tarea, ver más abajo).
- **`Future`**: representa el resultado de una tarea asíncrona; `.get()` bloquea hasta tener el resultado.
- **`CompletableFuture`**: permite componer operaciones asíncronas sin bloquear (`.thenApply`, `.thenCompose`, `.thenCombine`), y combinar varias tareas en paralelo (`allOf`, `anyOf`) — es lo que se usaría, por ejemplo, para llamar en paralelo a varios proveedores externos en HUB sin bloquear un thread por cada uno.

## synchronized vs Locks

- **`synchronized`**: mecanismo built-in del lenguaje, un monitor implícito por objeto. Simple pero rígido: no se puede intentar adquirir con timeout, no es interrumpible, no distingue lectura/escritura.
- **`ReentrantLock`** (`java.util.concurrent.locks`): más flexible — `tryLock(timeout)`, interrumpible, se puede usar con `Condition` para señalización fina. Coste: hay que liberar el lock manualmente en un `finally` (con `synchronized` el compilador lo garantiza).
- **`ReadWriteLock`**: permite múltiples lectores concurrentes pero escritura exclusiva — útil cuando las lecturas son mucho más frecuentes que las escrituras.

## Virtual Threads (Java 21)

- Threads gestionados por la JVM (no por el OS) — extremadamente baratos de crear (millones son viables), pensados para código **bloqueante de I/O** (llamadas HTTP, JDBC, etc.) sin necesitar pools acotados ni programación reactiva.
- No aportan más paralelismo de CPU (siguen compartiendo los cores reales) — el beneficio es no bloquear un thread de plataforma caro mientras se espera I/O.
- Caso de uso directo mencionado en [[04-stack-tecnologico|el stack de HUB]]: llamadas bloqueantes a proveedores externos — con virtual threads no hace falta un pool enorme para no saturar el sistema.

## Colecciones concurrentes

- **`ConcurrentHashMap`**: la alternativa thread-safe a `HashMap`. Desde Java 8 usa bloqueo a nivel de bucket (no un lock global como el antiguo `Hashtable`) — múltiples writers pueden progresar en paralelo si tocan buckets distintos. Ver detalle en [[Java - Colecciones Internals]].
- **`CopyOnWriteArrayList`**: cada escritura copia el array completo — lecturas sin lock, ideal cuando hay muchas más lecturas que escrituras (ej. listeners registrados).
- **`BlockingQueue`**: base para patrones productor-consumidor en memoria (`LinkedBlockingQueue`, `ArrayBlockingQueue`) — el mismo patrón que Rabbit/Kafka resuelven a nivel de infraestructura, pero dentro de una sola JVM.

## Preguntas típicas de entrevista

- ¿Por qué `ConcurrentHashMap` y no `synchronizedMap`? → granularidad del lock y throughput bajo contención.
- ¿Cuándo usarías virtual threads y cuándo no? → I/O-bound sí, CPU-bound no (no hay más cores).
- ¿Qué problema resuelve `CompletableFuture` frente a `Future` puro? → composición sin bloqueo, callbacks.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[Java - Colecciones Internals]] · [[04-stack-tecnologico]]
