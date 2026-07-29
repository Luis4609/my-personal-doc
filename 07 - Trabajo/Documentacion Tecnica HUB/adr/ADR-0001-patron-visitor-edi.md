---
tags: [trabajo, adr, hub, patrones-diseno]
---

# ADR-0001 — Patrón Visitor para procesar EDI V1 y V2

- Estado: Aceptada (decisión existente, racional reconstruido)
- Fecha: 2026-07-10

## Contexto

HUB debe procesar dos versiones del documento EDI (V1 legacy, V2 actual) con estructuras distintas. Las mismas operaciones (validación, persistencia, construcción de request por proveedor...) aplican a ambas. Sin un patrón, la lógica se llenaría de `instanceof`/`if version` repartidos por todo el código.

## Decisión

Usar el patrón **Visitor** (double dispatch): los modelos EDI exponen `accept(EdiVisitor)`; cada operación se implementa como un visitor con un método `visit` por versión.

## Alternativas consideradas

| Alternativa | Pros | Contras |
|---|---|---|
| `if/instanceof` disperso | Simple al inicio | Se degrada rápido, lógica duplicada, sin garantía de cubrir ambas versiones |
| Normalizar a modelo canónico único en el borde | Un solo camino interno | Mapeo con pérdida si V1/V2 difieren semánticamente; gran esfuerzo inicial |
| `sealed interface` + pattern matching `switch` (Java 21) | Exhaustividad en compilación, menos boilerplate | Lógica por operación dispersa en switches; menos convencional en equipos grandes |
| **Visitor** ✅ | Operaciones centralizadas y cohesionadas; añadir operación = clase nueva; el compilador obliga a tratar ambas versiones | Añadir EDI V3 toca todos los visitors; verbosidad |

## Consecuencias

- (+) Extensible en el eje que más crece: nuevas operaciones / nuevos proveedores.
- (+) El compilador fuerza a considerar V1 y V2 en cada operación nueva.
- (−) Alta fricción si aparece una V3 (cambio en todos los visitors) — asumido: las versiones cambian poco.
- (−) Curva de entrada para nuevos desarrolladores; documentar bien qué visitors existen.
- Nota: con Java 21, un refactor futuro a `sealed + switch` es viable si el boilerplate pesa (ver 05-mejoras #7).

Relacionado: [[ADR - Indice]] · [[../03-patrones-diseno|03-patrones-diseno]]
