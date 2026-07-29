---
tags: [trabajo, adr, hub]
---

# ADRs — Architecture Decision Records

Registro de decisiones de arquitectura de HUB. Los ADRs iniciales documentan decisiones **ya tomadas** en el proyecto (estado: Aceptada), con racional reconstruido — validar los `[ASUNCIÓN]`.

## Índice

| ADR | Título | Estado |
|---|---|---|
| [0001](ADR-0001-patron-visitor-edi.md) | Patrón Visitor para EDI V1/V2 | Aceptada |
| [0002](ADR-0002-persistencia-poliglota.md) | Persistencia políglota: MongoDB + SQL | Aceptada |
| [0003](ADR-0003-mensajeria-rabbit-kafka.md) | Mensajería: RabbitMQ (V1 + interno) y Kafka/REST (V2) | Aceptada |
| [0004](ADR-0004-azure-blob-storage.md) | Azure Blob Storage para ficheros | Aceptada (borrador) |

## Plantilla

```markdown
# ADR-NNNN — Título

- Estado: Propuesta | Aceptada | Deprecada | Sustituida por ADR-XXXX
- Fecha: YYYY-MM-DD
- Decisores:

## Contexto
Qué problema/fuerzas motivan la decisión.

## Decisión
Qué se decide, en afirmativo.

## Alternativas consideradas
Opción — pros / contras.

## Consecuencias
Positivas, negativas, riesgos, deuda asumida.
```

Relacionado: [[README|Documentación Técnica HUB]]
