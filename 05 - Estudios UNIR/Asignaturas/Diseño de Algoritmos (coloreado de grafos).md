---
tags: [estudios, unir, asignatura, algoritmos, grafos]
cuatrimestre: "[ASUNCIÓN]"
estado: en-curso
---

# 📘 Diseño de Algoritmos — Actividad: Coloreado de Grafos

> `[ASUNCIÓN]`: nombre de asignatura inferido de la mención en [[Sobre Mi]] ("FuelApp, coloreado de grafos"). Corrígeme el nombre real y el cuatrimestre cuando puedas.

## Sobre el problema de coloreado de grafos

El **graph coloring problem** consiste en asignar colores (o categorías) a los nodos de un grafo de forma que ningún par de nodos adyacentes comparta color, minimizando el número de colores usados (número cromático). Es un problema **NP-completo** en el caso general — de ahí que las soluciones prácticas usen heurísticas en vez de fuerza bruta.

### Aplicaciones típicas (para entender por qué se estudia)
- Asignación de horarios (exámenes que no pueden solaparse = nodos conectados)
- Asignación de registros en compiladores (registros de CPU como colores)
- Coloreado de mapas (el ejemplo clásico: países vecinos con distinto color)
- Asignación de frecuencias en redes

### Enfoques algorítmicos habituales
- **Backtracking exacto**: prueba colores nodo a nodo, retrocede si hay conflicto — garantiza solución óptima pero exponencial en el peor caso.
- **Heurística Greedy (Welsh-Powell)**: ordena nodos por grado descendente y asigna el primer color libre — rápido, no garantiza el óptimo.
- **DSATUR**: variante greedy que prioriza el nodo con más colores distintos ya usados en sus vecinos (grado de saturación).

Esto conecta directamente con el patrón de **backtracking** que toca en tu roadmap de LeetCode — ver [[Algoritmos - Patrones LeetCode]].

## Temario / bloques

1. `[ASUNCIÓN]` Complejidad algorítmica y NP-completitud
2. `[ASUNCIÓN]` Backtracking y poda
3. `[ASUNCIÓN]` Heurísticas y aproximación

## Actividades

| Actividad | Fecha entrega | Estado | ¿Portfolio? |
|---|---|---|---|
| Coloreado de grafos | | | Revisar si el código está en GitHub (Luis4609) y si merece limpiarse como proyecto de portfolio — ver [[Mejoras CV]] |

## Dudas / repasar antes del examen

-

Relacionado: [[Grado Ingenieria Informatica]] · [[Algoritmos - Patrones LeetCode]] · [[Mejoras CV]]
