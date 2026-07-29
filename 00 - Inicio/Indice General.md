---
tags: [organizacion, moc, indice]
---

# 🗺️ Índice General — Mapa del Vault

> MOC (Map of Content) del vault completo. Útil para navegar sin depender solo de la barra de carpetas, y para entender qué tag usar en una nota nueva.

## Estructura de carpetas

| Carpeta | Contenido |
|---|---|
| `00 - Inicio` | Dashboard, horario, revisión semanal, este índice |
| `01 - Carrera` | Búsqueda de empleo, CV, entrevistas, certificación AWS |
| `02 - Ingles` | Plan de inglés, vocabulario |
| `03 - Salud` | Plan de salud, alimentación/dieta, entrenamiento, condición física, suplementos, registro de peso |
| `04 - Finanzas` | Plan financiero, seguimiento mensual, gastos (mensuales + viaje Japón), ahorros por metas (casa/boda/tecnología), inversiones |
| `05 - Estudios UNIR` | Grado de Ingeniería Informática: hub + asignaturas |
| `06 - Conocimiento Tecnico` | AWS, Java/Spring, algoritmos y system design — contenido reutilizable, no atado a una empresa ni asignatura |
| `07 - Trabajo` | Documentación técnica de HUB (Inditex) y proyectos de arquitectura |
| `08 - Diario` | Diario ligero (notas diarias), log de decisiones y plantillas |

## Notas hub (punto de entrada de cada área)

- [[Dashboard]]
- [[Plan de Carrera]]
- [[Plan de Ingles]]
- [[Plan de Salud]]
- [[Plan Financiero]]
- [[Grado Ingenieria Informatica]]
- [[Conocimiento Tecnico]]
- [[Trabajo]]
- [[Ahorros]] · [[Inversiones]] · [[Gastos - Indice]]
- [[Diario]] · [[Decisiones - Indice]] — historia y porqués (el "second brain")
- [[Plan de Estudio - Julio 2026]] — ejecución mensual concreta (AWS + patrones + proyecto + inglés)

## Glosario de tags

Usa estos tags en el frontmatter (`tags: [...]`) para poder filtrar en el panel de tags de Obsidian o con `tag:#loquesea` en la búsqueda.

| Tag | Para qué |
|---|---|
| `#prioridad-1` / `#prioridad-2` / `#prioridad-3` | Prioridad relativa del área (ver [[Dashboard]]) |
| `#carrera`, `#ingles`, `#salud`, `#finanzas` | Área de vida principal de la nota |
| `#estudios`, `#unir`, `#asignatura` | Contenido específico del grado |
| `#conocimiento-tecnico` | Nota de estudio técnico reutilizable (no ligada a una asignatura o empresa concreta) |
| `#aws`, `#java`, `#algoritmos`, `#system-design`, `#sql`, `#mongodb`, `#patrones-diseno` | Sub-tema técnico específico |
| `#trabajo`, `#hub`, `#adr` | Documentación o decisiones del proyecto actual (Inditex/HUB) |
| `#ahorros`, `#inversiones`, `#gastos`, `#vivienda`, `#boda`, `#tecnologia` | Sub-tema financiero específico |
| `#dieta`, `#nutricion`, `#entrenamiento`, `#condicion-fisica`, `#suplementos` | Sub-tema de salud específico |
| `#plan-mensual` | Plan de ejecución concreto para un mes/periodo (se vuelve histórico al pasar el mes) |
| `#diario`, `#daily`, `#decision` | Notas del diario, notas diarias y entradas del log de decisiones |
| `#organizacion`, `#moc` | Notas de meta-organización del propio vault (esta y similares) |
| `#dashboard`, `#plantilla` | Notas de utilidad/plantilla, no de contenido |

## Convenciones del vault

1. **Wikilinks siempre que se mencione otra nota** (`[[Nombre Nota]]`), aunque sea de otra carpeta — Obsidian resuelve por nombre de archivo, no por ruta.
2. **Sección "Relacionado:" al final de cada nota** con los enlaces más relevantes — mantiene el grafo conectado y facilita volver al contexto.
3. **`[ASUNCIÓN]`** marca contenido que Claude ha inferido y que Luis debe validar o corregir (ya usado en `07 - Trabajo` y ahora también en `05 - Estudios UNIR`).
4. Evitar nombres de archivo duplicados entre carpetas (ej. dos `README.md`) — Obsidian resuelve wikilinks por nombre único en todo el vault, no por carpeta; si hace falta un nombre genérico, usar aliases en el frontmatter en vez de duplicar el basename.

## Cómo sacarle partido en Obsidian

- **Graph view**: con esta estructura de enlaces deberías ver 3-4 clusters claros (Carrera+Conocimiento Técnico+Trabajo muy conectados entre sí; Salud e Inglés más aislados) — si un área nueva aparece totalmente desconectada del resto, es señal de que falta enlazarla.
- **Backlinks** (panel lateral): antes de crear una nota nueva sobre un concepto, mira si ya existe algo enlazable en vez de duplicar contenido.
- **Tags pane**: filtra por `#conocimiento-tecnico` para ver solo el material de estudio técnico, o por `#unir` para ver solo lo del grado.

Relacionado: [[Dashboard]] · [[Sobre Mi]]
