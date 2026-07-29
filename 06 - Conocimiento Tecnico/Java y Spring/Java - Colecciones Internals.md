---
tags: [conocimiento-tecnico, java, colecciones]
---

# ☕ Java — Colecciones Internals (HashMap, ConcurrentHashMap)

> Punto débil declarado en [[Preparacion Entrevistas]]. El objetivo de examen/entrevista no es memorizar el código fuente, sino poder explicar el *por qué* de cada decisión de diseño.

## HashMap — cómo funciona por dentro

- Array de **buckets**; la posición se calcula con `hash(key) % capacidad` (en la práctica, una operación bit a bit sobre la potencia de 2).
- Colisiones (dos claves al mismo bucket) se resuelven encadenando entradas en una **lista enlazada** dentro del bucket.
- **Desde Java 8**: si un bucket acumula ≥8 entradas (y la tabla tiene ≥64 buckets), la lista se convierte en un **árbol rojo-negro** — pasa de O(n) a O(log n) en el peor caso de muchas colisiones (mitiga ataques de colisión de hash y hashes mal distribuidos).
- **Load factor** (por defecto 0.75): cuando el mapa supera `capacidad × load factor` entradas, se **redimensiona** (duplica capacidad y rehashea todo) — operación cara, de ahí que dimensionar la capacidad inicial si se conoce el tamaño esperado evite resizes innecesarios.
- `hashCode()` mal distribuido = todas las claves al mismo bucket = degrada a lista enlazada (o árbol) de todas las entradas = O(n) en vez de O(1) amortizado.

## ConcurrentHashMap — qué cambió respecto a Hashtable

- **Hashtable / `synchronizedMap`**: un único lock global — solo un thread puede tocar el mapa a la vez, sea cual sea la operación.
- **ConcurrentHashMap (Java 8+)**: bloqueo a **nivel de bucket** (usa `synchronized` sobre el primer nodo del bucket + operaciones CAS sin lock donde es posible) — múltiples threads pueden escribir en buckets distintos en paralelo.
- **Lecturas sin lock**: `get()` no bloquea (usa `volatile` y `Unsafe`/`VarHandle` para visibilidad) — las lecturas nunca esperan a las escrituras.
- **Operaciones atómicas útiles**: `computeIfAbsent`, `merge`, `putIfAbsent` — evitan el patrón "check-then-act" que no es atómico si se hace con `get()` + `put()` separados.
- **No permite null** como clave ni valor (a diferencia de `HashMap`) — decisión deliberada para evitar ambigüedad entre "no está la clave" y "el valor es null" en un entorno concurrente.

## Otras estructuras que suelen preguntar

- **`LinkedHashMap`**: mantiene orden de inserción (o de acceso, configurable) — base para implementar una caché **LRU** sencilla sobrescribiendo `removeEldestEntry`.
- **`TreeMap`**: árbol rojo-negro ordenado por clave (o `Comparator`) — O(log n) en vez de O(1), pero permite rangos ordenados (`headMap`, `tailMap`, `firstKey`...).

## Preguntas típicas de entrevista

- ¿Por qué HashMap no garantiza orden y LinkedHashMap sí?
- ¿Qué pasa si el `hashCode()` de tus objetos siempre devuelve el mismo valor?
- Diferencia entre `ConcurrentHashMap` y `Collections.synchronizedMap(new HashMap<>())`.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[Java - Concurrencia]] · [[Algoritmos - Patrones LeetCode]]
