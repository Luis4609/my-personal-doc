---
tags: [conocimiento-tecnico, algoritmos, leetcode]
---

# 🧩 Algoritmos — Patrones LeetCode (Neetcode 150)

> Guía de patrones para el roadmap de [[Plan de Carrera]]. Orden recomendado: arrays/strings → hashmaps → two pointers → sliding window → stacks → binary search → linked lists → trees → heaps → backtracking → grafos → programación dinámica.

## Resumen de patrones

| Patrón | Cuándo se reconoce | Idea central |
|---|---|---|
| **Two pointers** | Array/string ordenado, buscar pares o eliminar duplicados | Dos índices que avanzan según una condición, evita el O(n²) de fuerza bruta |
| **Sliding window** | Subarray/substring contiguo con una propiedad (suma, longitud, caracteres únicos) | Ventana que crece/encoge sin recalcular desde cero en cada paso |
| **Hashmaps** | Búsqueda O(1), contar frecuencias, detectar duplicados/complementos | Cambiar tiempo de búsqueda O(n) por espacio |
| **Stacks** | Balanceo de paréntesis, "siguiente mayor elemento", evaluación de expresiones | LIFO — lo último que entra es lo primero que se necesita resolver |
| **Binary search** | Array ordenado, o "buscar el punto donde una condición cambia" | Descartar la mitad del espacio de búsqueda en cada paso — O(log n) |
| **Linked lists** | Manipulación de estructura (revertir, detectar ciclo, fusionar) | Cuidado con perder referencias al reenlazar; usar punteros lento/rápido para ciclos (Floyd) |
| **Trees (DFS/BFS)** | Recorridos, validación de propiedades, camino más corto en árbol | DFS (recursión/stack) para explorar en profundidad; BFS (cola) para nivel a nivel / camino más corto |
| **Heaps / Priority Queue** | "los K mayores/menores", mediana en flujo de datos | Acceso O(1) al mínimo/máximo, inserción O(log n) |
| **Backtracking** | Generar todas las combinaciones/permutaciones válidas, sudoku, N-reinas | Probar, si falla deshacer y probar otra rama — poda temprana para no explorar ramas inválidas. Ver aplicación concreta en [[Diseño de Algoritmos (coloreado de grafos)]] |
| **Grafos (BFS/DFS/Union-Find)** | Conectividad, camino más corto sin pesos (BFS), ciclos, componentes | BFS para camino más corto en grafo no ponderado; Union-Find para detectar componentes/ciclos eficientemente |
| **Programación dinámica** | El problema se puede partir en subproblemas que se solapan | Memoization (top-down) o tabulación (bottom-up) — identificar el estado mínimo necesario es la parte difícil |

## Reglas de práctica (de [[Preparacion Entrevistas]])

- 25 min intentándolo solo → si no sale, ver la solución, entenderla, y **rehacerla de cero al día siguiente** (no solo releerla).
- Explicar en voz alta mientras se resuelve (*thinking out loud*) — practicar esto en español y en inglés (ver [[Vocabulario Entrevistas]]).
- Repasar complejidad Big-O de cada solución, no solo si "pasa los tests".

## Conexión con la UNIR

Si una asignatura toca complejidad algorítmica, NP-completitud o backtracking (ej. [[Diseño de Algoritmos (coloreado de grafos)]]), es la misma base teórica que aquí — no lo estudies dos veces por separado, enlaza.

Relacionado: [[Conocimiento Tecnico]] · [[Plan de Carrera]] · [[Preparacion Entrevistas]] · [[System Design - Fundamentos]]
