---
tags: [conocimiento-tecnico, java, jvm, garbage-collection]
---

# ☕ Java — JVM: Memoria y Garbage Collection

## Áreas de memoria

- **Heap**: donde viven los objetos. Dividido generacionalmente:
  - **Young Generation** (Eden + 2 Survivor spaces): la mayoría de objetos mueren jóvenes (hipótesis generacional) — se recolecta frecuentemente y rápido (**Minor GC**).
  - **Old Generation (Tenured)**: objetos que sobreviven varios ciclos de Young se "promocionan" aquí — se recolecta con menos frecuencia pero es más costoso (**Major/Full GC**).
- **Metaspace** (sustituyó a PermGen desde Java 8): metadatos de clases, fuera del heap, crece dinámicamente (con límite configurable).
- **Stack**: uno por thread, guarda frames de método (variables locales, referencias) — de ahí que un `StackOverflowError` sea por recursión sin caso base, no por falta de heap.

## Recolectores de basura (garbage collectors)

| GC | Cuándo usarlo | Idea clave |
|---|---|---|
| **Serial** | Apps pequeñas, un solo thread | Simple, pausas largas, un solo core |
| **Parallel** | Throughput por encima de latencia | Varios threads recolectando, pero con pausas "stop-the-world" |
| **G1 (Garbage First)** | Default desde Java 9, propósito general | Divide el heap en regiones, prioriza recolectar las regiones con más basura primero; pausas predecibles y configurables |
| **ZGC / Shenandoah** | Heaps muy grandes, pausas de baja latencia críticas | Pausas sub-milisegundo casi independientes del tamaño del heap |

Para un servicio como HUB (alto tráfico, latencia importa) la elección entre G1 y ZGC es una decisión real de tuning — relacionado con la pregunta abierta de observabilidad en [[04-stack-tecnologico]].

## Conceptos que suelen preguntar

- **Stop-the-world**: pausa en la que todos los threads de aplicación se detienen mientras el GC trabaja — el objetivo de los GCs modernos (G1, ZGC) es minimizar su frecuencia y duración, no eliminarla del todo.
- **Memory leak en Java pese a tener GC**: ocurre cuando algo mantiene una referencia viva a objetos que ya no se usan (ej. listeners no desregistrados, entradas en una caché sin límite ni TTL, `ThreadLocal` no limpiado en un pool de threads reutilizados).
- **`-Xms` / `-Xmx`**: tamaño inicial y máximo del heap — fijarlos iguales evita el coste de resize dinámico en producción.
- **Escape analysis**: el JIT puede detectar que un objeto no "escapa" del método y asignarlo en el stack (o eliminarlo, *scalar replacement*) en vez del heap — optimización transparente, relevante para entender por qué no todo objeto genera presión real de GC.

## Preguntas típicas de entrevista

- ¿Por qué la mayoría de objetos se recolectan en la Young Generation?
- ¿Qué pasa si tienes muchas pausas Full GC frecuentes? → síntoma de objetos promocionando demasiado rápido a Old Gen, o Old Gen infradimensionada.
- ¿Cómo depurarías un memory leak en producción? → heap dumps, herramientas como Eclipse MAT, buscar retenedores de referencias.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[Java - Concurrencia]] · [[04-stack-tecnologico]]
