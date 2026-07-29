---
tags: [trabajo, documentacion-tecnica, hub, inditex]
---

# Documentación Técnica — HUB (Facturación Inditex)

Base de conocimiento del servicio **HUB**: construcción de requests e integración con proveedores externos (proxies fiscales ante las haciendas de cada país).

## Índice

| Doc | Contenido |
|---|---|
| [01-vision-general.md](01-vision-general.md) | Qué es HUB, contexto de negocio, responsabilidades |
| [02-arquitectura.md](02-arquitectura.md) | Diagramas (Mermaid): contexto, componentes, flujos EDI V1/V2 |
| [03-patrones-diseno.md](03-patrones-diseno.md) | Patrones usados (Visitor, etc.) y candidatos |
| [04-stack-tecnologico.md](04-stack-tecnologico.md) | Java 21, Spring Boot, Mongo, SQL, Rabbit, Kafka, Azure Blob |
| [05-mejoras-y-dudas.md](05-mejoras-y-dudas.md) | Posibles mejoras, deuda técnica, preguntas abiertas |
| [adr/](adr/ADR%20-%20Indice.md) | Architecture Decision Records |

## Estado

- Creado: 2026-07-10
- Los contenidos marcados como `[ASUNCIÓN]` son hipótesis de Claude pendientes de validar por Luis.

## Cómo ampliar

Cuéntale a Claude nuevos temas (conexiones con otras plataformas, flujos, decisiones) y se irán añadiendo aquí: nuevos ADRs en `adr/`, diagramas en `02-arquitectura.md`, patrones en `03-patrones-diseno.md`.

Relacionado: [[Preparacion Entrevistas]] (HUB como ejemplo estrella de system design) · [[System Design - Fundamentos]] · [[ADR - Rediseno Arquitectura Datos Facturacion]] (evolución de la persistencia de este mismo dominio)
