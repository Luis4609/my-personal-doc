---
tags: [trabajo, adr, agentes-ia, openshift, langgraph]
aliases: ["ADR - Resolucion Automatica Pedidos Bloqueados"]
---

# ADR-001: Arquitectura del Sistema de Resolución Automática de Pedidos Bloqueados

> Relacionado: [[README|Documentación Técnica HUB]] · [[ADR - Rediseno Arquitectura Datos Facturacion]] · [[System Design - Fundamentos]]

**Status:** Proposed  
**Date:** 2026-05-30  
**Deciders:** Equipo de arquitectura, Tech Lead, Product Owner  
**Revisión sugerida:** Antes de iniciar sprint de implementación v1

---

## Contexto

Existe un problema operacional recurrente: pedidos que quedan bloqueados en estados de espera debido a timeouts, errores de terceros, o eventos de auditoría sin respuesta. La resolución actual es manual — un operador investiga las fuentes de datos (SQL, MongoDB, Grafana/Loki), diagnostica el problema y ejecuta una acción correctiva (retry, rollback u otras maniobras).

Este proceso es lento, propenso a error humano y no escala. El objetivo es construir un sistema agente que automatice la investigación y proponga (v1) o ejecute (v2/v3) la resolución, manteniendo al operador en el loop de decisión en la primera versión.

### Restricciones conocidas

- Infraestructura on-premises sobre **OpenShift** (sin opción de cloud público)
- El LLM debe poder desplegarse on-prem o conectarse vía API interna
- Fuentes de datos existentes: PostgreSQL/SQL, MongoDB, Grafana + Loki
- Notificación al operador via **email** (Slack no disponible)
- El equipo tiene experiencia en **Python**
- v1 requiere **Human-in-the-Loop obligatorio** — el agente nunca ejecuta sin aprobación
- v2 introduce UI propia con dashboards de confianza, historial y métricas

### Problema a resolver por versión

| Versión | Alcance |
|---------|---------|
| **v1** | Investigación automática + propuesta + HITL por email |
| **v2** | Auto-ejecución en casos de alta confianza (>95%) + UI propia |
| **v3** | Autonomía total con alertas de excepción |

---

## Flujo del sistema (referencia de diseño)

```
Input (API Call / DB Polling / Trigger Manual)
  └─► Orchestrator Agent
        ├─► [FASE 1] Investigation Agent
        │     ├─► SQL Tool        → estado del pedido, tiempo en espera
        │     ├─► MongoDB Tool    → BH Audit Events, Traffic Audit (req/res tercero)
        │     └─► Grafana/Loki   → logs, métricas
        │     └─► Investigation Report (con fuentes fallidas marcadas si aplica)
        └─► [FASE 2] Resolution Agent
              ├─► Knowledge Base (RAG) — LECTURA
              └─► Análisis + nivel de confianza
                    └─► Email HITL al operador
                          ├─► [APRUEBA]  → Business Management → RESULTADO → KB ESCRITURA
                          ├─► [RECHAZA: solución incorrecta] → re-razonar (vuelve a análisis)
                          └─► [RECHAZA: datos incorrectos]  → re-investigar (vuelve a Fase 1)
```

**Decisiones de diseño incorporadas:**
- Si una fuente de datos falla parcialmente, el reporte se genera con datos disponibles y marca qué fuentes fallaron — el flujo no se bloquea
- El feedback loop de rechazo es diferenciado: "datos incorrectos" re-investiga, "solución incorrecta" re-razona
- La KB es **solo lectura** durante el análisis; **escritura** solo cuando el operador confirma y el resultado se registra (evita que el sistema aprenda de decisiones no validadas)

---

## Validación: ¿Es correcto usar Python + SDK?

**Sí. Python es la opción correcta para este sistema.** Razones:

1. **Ecosistema dominante para agentes LLM** — LangGraph, LangChain, Anthropic SDK, y todos los frameworks relevantes tienen Python como lenguaje de primera clase.
2. **Claude Agent SDK** (Anthropic, renombrado de Claude Code SDK en 2025) está disponible en Python y es el toolkit oficial para agentes de producción. Soporta el mismo loop de agente que Claude Code.
3. **Compatibilidad con OpenShift** — Python en contenedores Docker/Podman es el patrón estándar en OpenShift. No hay fricción.
4. **Integración con herramientas existentes** — Drivers maduros para PostgreSQL (`psycopg2`, `asyncpg`), MongoDB (`pymongo`, `motor`), y APIs de Grafana/Loki.
5. **LangGraph en Kubernetes/OpenShift** — Documentado y usado en producción en 2026. Red Hat AI Enterprise (Feb 2026) soporta explícitamente LangGraph sobre OpenShift.

**Alternativas consideradas y descartadas:**
- **TypeScript/Node.js** — Soporte de segunda clase en LangGraph; el equipo no tiene experiencia.
- **Java/Go** — Sin ecosistema maduro para agentes LLM en 2026.

---

## Opciones consideradas

---

### Opción A: LangGraph + pgvector + Resend (Stack integrado)

**Descripción:** Orquestación con LangGraph modelando el flujo como grafo dirigido con estado. Knowledge Base usando pgvector sobre el mismo PostgreSQL existente. Email HITL con Resend API y tokens de aprobación de un solo uso.

#### Componentes

| Capa | Tecnología | Hosting |
|------|-----------|---------|
| Orquestación | LangGraph | Pod OpenShift |
| Estado / Checkpoints | PostgreSQL (existente) | On-prem |
| Knowledge Base | pgvector extension | On-prem (mismo PG) |
| LLM | Claude API vía proxy interno / modelo local | On-prem o API |
| Email HITL | Resend API + endpoints FastAPI | Pod OpenShift |
| Observabilidad | LangSmith (self-hosted) | Pod OpenShift |

#### Arquitectura de deployment en OpenShift

```
OpenShift Cluster
├── Namespace: agent-system
│   ├── Deployment: orchestrator-agent     (LangGraph, FastAPI)
│   ├── Deployment: investigation-agent    (LangGraph node)
│   ├── Deployment: resolution-agent       (LangGraph node + pgvector queries)
│   ├── Deployment: hitl-webhook           (recibe aprobaciones por email)
│   ├── CronJob: db-poller                 (trigger por polling)
│   └── Service + Route: agent-api         (trigger manual / API call)
├── Namespace: agent-infra
│   ├── StatefulSet: postgresql            (con pgvector extension)
│   └── Deployment: langsmith              (observabilidad)
└── ConfigMap / Secrets: credenciales DB, API keys LLM, Resend
```

#### Flujo HITL por email

```
1. Agente genera propuesta
2. FastAPI genera token UUID (TTL 48h, almacenado en PG)
3. Resend envía email con:
   - Diagnóstico completo
   - Nivel de confianza
   - Fuentes consultadas (con estado ✅/⚠️)
   - Botones: [Aprobar →/approve?token=xyz] [Rechazar →/reject?token=xyz]
4. Operador hace click
5. Webhook valida token, marca como usado
6. LangGraph checkpoint se reactiva y continúa el flujo
```

| Dimensión | Evaluación |
|-----------|------------|
| Complejidad inicial | Media |
| Complejidad operacional | Baja (una sola base de datos) |
| Costo infra | Bajo (reutiliza PostgreSQL existente) |
| Escalabilidad KB | Limitada a ~10M vectores con pgvector |
| Madurez en OpenShift | Alta (LangGraph en K8s documentado) |
| Control del flujo | Alto (grafo explícito, cada nodo es auditable) |
| HITL nativo | Sí (`interrupt_before` en LangGraph) |
| Time to v1 | ~6-8 semanas |

**Pros:**
- Una sola base de datos para estado, checkpoints y KB — simplifica operaciones
- LangGraph modela exactamente el diagrama de diseño (nodos = fases, arcos = transiciones)
- `interrupt_before` es el mecanismo nativo de LangGraph para HITL — no requiere workarounds
- LangSmith da visibilidad completa de cada paso del agente sin instrumentación adicional
- pgvector suficiente para v1 (volumen de casos históricos bajo inicialmente)
- Red Hat AI Enterprise (Feb 2026) soporta LangGraph sobre OpenShift explícitamente

**Contras:**
- pgvector tiene límites de escala (~10M vectores); migración necesaria en v2/v3
- LangGraph tiene curva de aprendizaje media (concepto de grafo dirigido con estado)
- Resend es un servicio externo — requiere salida de red desde OpenShift (o relay interno)

---

### Opción B: Anthropic Claude Agent SDK + Qdrant + SMTP interno

**Descripción:** Orquestación con el Claude Agent SDK oficial de Anthropic. Knowledge Base sobre Qdrant self-hosted (open source). Email HITL usando el servidor SMTP corporativo interno (sin dependencia externa).

#### Componentes

| Capa | Tecnología | Hosting |
|------|-----------|---------|
| Orquestación | Claude Agent SDK (Python) | Pod OpenShift |
| Estado / Checkpoints | Redis | Pod OpenShift |
| Knowledge Base | Qdrant | Pod OpenShift |
| LLM | Claude API | API externa / proxy |
| Email HITL | SMTP corporativo + endpoints FastAPI | On-prem total |
| Observabilidad | Datadog / ELK existente | On-prem |

#### Arquitectura de deployment en OpenShift

```
OpenShift Cluster
├── Namespace: agent-system
│   ├── Deployment: claude-agent-runner    (Claude Agent SDK, FastAPI)
│   ├── Deployment: hitl-webhook           (recibe aprobaciones)
│   ├── CronJob: db-poller
│   └── Service + Route: agent-api
├── Namespace: agent-infra
│   ├── StatefulSet: qdrant                (vector DB, open source)
│   ├── StatefulSet: redis                 (checkpoints de estado)
│   └── ConfigMap / Secrets
```

#### Diferencia clave en el agente

Con el Claude Agent SDK, el flujo se define como herramientas que el modelo puede llamar, en lugar de nodos explícitos de grafo. El SDK gestiona el loop de agente (tool call → resultado → siguiente decisión).

```python
# Ejemplo conceptual
agent = Agent(
    model="claude-opus-4-8",
    tools=[sql_tool, mongo_tool, grafana_tool, kb_search_tool],
    system_prompt=INVESTIGATION_PROMPT
)

# HITL: el agente llama a `request_human_approval` como herramienta
# el SDK pausa hasta recibir respuesta
```

| Dimensión | Evaluación |
|-----------|------------|
| Complejidad inicial | Baja-Media |
| Complejidad operacional | Media (Redis + Qdrant adicionales) |
| Costo infra | Medio (más componentes) |
| Escalabilidad KB | Alta (Qdrant escala a billones de vectores) |
| Madurez en OpenShift | Media (Claude Agent SDK más nuevo) |
| Control del flujo | Medio (el modelo decide el flujo, no el código) |
| HITL nativo | Requiere implementación custom como tool |
| Time to v1 | ~5-7 semanas |

**Pros:**
- SDK oficial de Anthropic — alineado con la dirección del ecosistema Claude
- Qdrant escala sin límite para v2/v3 — no hay migración de KB necesaria
- SMTP corporativo interno — cero dependencias externas de red para email
- Menor boilerplate inicial que LangGraph
- Hybrid search (BM25 + vector) en Qdrant mejora calidad de retrieval vs pgvector

**Contras:**
- El flujo es menos determinista — el modelo decide qué herramienta usar y en qué orden (riesgo en producción donde el flujo debe ser auditable)
- HITL requiere implementación custom (no hay `interrupt_before` nativo)
- Redis como capa de estado adicional aumenta la complejidad operacional
- Claude Agent SDK es más nuevo — menos casos documentados en OpenShift
- Qdrant requiere gestión de infra adicional desde día 1

---

## Análisis de trade-offs

| Dimensión | Opción A (LangGraph) | Opción B (Agent SDK) |
|-----------|---------------------|---------------------|
| **Determinismo del flujo** | ⭐⭐⭐ Alto — grafo explícito | ⭐⭐ Medio — el modelo decide |
| **Auditabilidad** | ⭐⭐⭐ Cada nodo es un paso auditable | ⭐⭐ Depende de logging manual |
| **HITL nativo** | ⭐⭐⭐ `interrupt_before` built-in | ⭐⭐ Custom como tool |
| **Simplicidad operacional** | ⭐⭐⭐ Un solo PG para todo | ⭐⭐ PG + Redis + Qdrant |
| **Escalabilidad KB v2/v3** | ⭐⭐ Migración necesaria | ⭐⭐⭐ Sin migración |
| **Alineación ecosistema** | ⭐⭐ LangChain/LangGraph (tercero) | ⭐⭐⭐ Anthropic oficial |
| **Time to v1** | ~6-8 semanas | ~5-7 semanas |
| **Riesgo en producción** | Bajo | Medio |

**Punto crítico:** Para un sistema que toma decisiones sobre pedidos reales, el **determinismo y la auditabilidad** son más importantes que la velocidad de desarrollo. Si el agente toma un camino inesperado y propone una acción incorrecta, necesitas saber exactamente por qué.

---

## Decisión

**Opción A: LangGraph + pgvector + Resend** para v1.

**Justificación:**

1. El flujo en dos fases (Investigación → Resolución) con HITL en el medio es exactamente el patrón que LangGraph modela nativamente. El diagrama de diseño y el código serían isomorfos.

2. `interrupt_before` de LangGraph es el mecanismo exacto para pausar el flujo hasta recibir la aprobación del operador — sin workarounds.

3. En v1 la auditabilidad es crítica: cada decisión del agente debe ser trazable. LangSmith + LangGraph dan esto sin instrumentación extra.

4. pgvector sobre PostgreSQL existente elimina una pieza de infra. Para el volumen de casos de v1, es más que suficiente.

5. La migración a Qdrant en v2 es un cambio limpio de capa de retrieval — no afecta la lógica del agente.

**Revisitar esta decisión si:**
- El volumen de casos en KB supera 5M registros antes de v2
- El equipo encuentra la curva de LangGraph bloqueante después de 2 semanas
- El servidor SMTP corporativo resulta ser la opción más simple que Resend (en ese caso adoptar el patrón de email de Opción B manteniendo LangGraph)

---

## Consecuencias

**Lo que se vuelve más fácil:**
- Debugging del comportamiento del agente (LangSmith + grafo explícito)
- Añadir nuevas fases al flujo (nuevos nodos en el grafo)
- Evolución a v2 (cambiar `interrupt_before` a condicional por confianza)
- Escalar horizontalmente el runner de agentes (pods stateless en OpenShift)

**Lo que se vuelve más difícil:**
- Añadir comportamiento no-determinista o exploratorio al agente (el grafo es rígido)
- Migrar la KB en v2 (cambio de pgvector a Qdrant requiere re-indexar)

**Lo que habrá que revisar antes de v2:**
- Definir el umbral de confianza exacto para auto-ejecución (actualmente propuesto: >95%)
- Diseño de la UI propia: dashboards de confianza, historial de casos, métricas de aprobación/rechazo
- Estrategia de migración de KB: pgvector → Qdrant sin downtime
- Modelo LLM on-prem vs API externa: si los datos son sensibles, evaluar Mistral/Llama on-prem

---

## Stack técnico final (v1)

```
Lenguaje:        Python 3.12+
Orquestación:    LangGraph 1.x
API layer:       FastAPI
Checkpoints:     PostgreSQL (existente) via LangGraph PostgresSaver
Knowledge Base:  pgvector sobre PostgreSQL existente
LLM:             Claude claude-opus-4-8 (via Anthropic API o proxy interno)
Email HITL:      Resend API + tokens UUID (TTL 48h) almacenados en PG
Observabilidad:  LangSmith self-hosted en OpenShift
Contenedores:    Docker → OpenShift (Deployment + CronJob + Route)
Secrets:         OpenShift Secrets / Vault
```

---

## Action Items

### v1 — Setup y fundamentos
1. [ ] Validar conectividad desde OpenShift hacia Anthropic API (o definir proxy interno)
2. [ ] Habilitar extensión `pgvector` en PostgreSQL existente
3. [ ] Definir schema de la Knowledge Base: estructura de casos, embeddings, metadatos por mercado/proveedor
4. [ ] Implementar SQL Tool, MongoDB Tool, Grafana/Loki Tool como herramientas LangGraph
5. [ ] Implementar Investigation Agent (Fase 1) con manejo de fuentes parciales
6. [ ] Implementar Resolution Agent (Fase 2) con RAG sobre pgvector
7. [ ] Implementar HITL: generación de tokens, envío de email con Resend, webhook de recepción
8. [ ] Integrar `interrupt_before` en el nodo de propuesta → reactivación tras aprobación
9. [ ] Implementar feedback loop diferenciado (datos incorrectos vs solución incorrecta)
10. [ ] Implementar escritura a KB solo tras confirmación del operador
11. [ ] Desplegar LangSmith self-hosted en OpenShift
12. [ ] Construir Helm chart / manifiestos OpenShift para todos los componentes
13. [ ] Definir runbook operacional: qué hacer si el agente propone algo inesperado

### v2 — Autonomía progresiva + UI
14. [ ] Diseñar UI propia: dashboard de casos, nivel de confianza, historial, métricas de HITL
15. [ ] Definir umbral exacto de auto-ejecución (propuesta: >95% confianza + tipo de caso conocido)
16. [ ] Implementar condicional en LangGraph: HITL vs auto-ejecutar según confianza
17. [ ] Planificar migración KB: pgvector → Qdrant

### v3 — Autonomía total
18. [ ] Definir criterios de excepción que siempre requieren humano (independiente de confianza)
19. [ ] Implementar sistema de alertas de excepción

---

## Referencias y contexto de investigación

- [LangGraph Multi-Agent Orchestration Enterprise 2026](https://devops.gheware.com/blog/posts/langgraph-multi-agent-orchestration-enterprise-2026.html)
- [How to Deploy LangGraph Agents to Kubernetes](https://medium.com/@yuxiaojian/how-to-deploy-langgraph-agents-to-kubernetes-b3216d0cc961)
- [Claude Agent SDK — Anthropic](https://github.com/anthropics/claude-agent-sdk-python)
- [Human-in-the-Loop AI Agent — Temporal Docs](https://docs.temporal.io/ai-cookbook/human-in-the-loop-python)
- [Best Vector Databases for RAG 2026 — TiDB](https://www.pingcap.com/compare/best-vector-database/)
- [CrewAI vs LangGraph vs AutoGen 2026 — OpenAgents](https://openagents.org/blog/posts/2026-02-23-open-source-ai-agent-frameworks-compared)
- [Human-in-the-Loop Patterns for AI Agents 2026](https://myengineeringpath.dev/genai-engineer/human-in-the-loop/)
