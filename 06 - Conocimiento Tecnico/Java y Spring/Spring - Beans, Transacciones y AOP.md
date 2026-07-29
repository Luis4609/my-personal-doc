---
tags: [conocimiento-tecnico, java, spring]
---

# 🌱 Spring — Ciclo de Vida de Beans, Transacciones y AOP

## Ciclo de vida de un bean

1. **Instanciación** (constructor).
2. **Inyección de dependencias** (por constructor — recomendado, permite inmutabilidad y falla rápido si falta una dependencia; por setter; o por campo con `@Autowired`, menos recomendable por dificultar testing).
3. Callbacks de inicialización: `@PostConstruct` → `InitializingBean.afterPropertiesSet()` → `init-method` configurado.
4. Bean listo y en uso.
5. Al cerrar el contexto: `@PreDestroy` → `DisposableBean.destroy()` → `destroy-method`.

## Scopes

- **`singleton`** (default): una sola instancia por contenedor Spring — cuidado con guardar estado mutable aquí, se comparte entre todas las requests/threads.
- **`prototype`**: nueva instancia cada vez que se pide al contenedor.
- **`request` / `session`**: una instancia por request HTTP / por sesión (solo en contexto web).

## Transacciones (`@Transactional`)

- **Propagación** (qué pasa si un método transaccional llama a otro transaccional):
  - `REQUIRED` (default): usa la transacción existente si la hay, si no crea una nueva.
  - `REQUIRES_NEW`: siempre crea una transacción nueva, suspendiendo la actual — útil para que un log/auditoría se confirme aunque la operación principal haga rollback.
  - `NESTED`: savepoint dentro de la transacción existente — permite rollback parcial.
- **Aislamiento** (`isolation`): controla qué fenómenos de concurrencia se permiten entre transacciones concurrentes — ver [[SQL - Indices y Transacciones]] para el detalle de cada nivel.
- **Trampa clásica de examen/entrevista**: `@Transactional` en un método **privado**, o llamado **desde dentro de la misma clase** (self-invocation), **no funciona** — Spring implementa `@Transactional` con proxies (AOP), y al llamar `this.metodo()` te saltas el proxy por completo.
- **Rollback**: por defecto solo hace rollback ante `RuntimeException` no capturadas (no ante excepciones checked) — hay que declarar `rollbackFor` explícitamente si se necesita rollback ante una excepción checked.

## AOP (Aspect-Oriented Programming)

- **Idea**: extraer *cross-cutting concerns* (logging, transacciones, seguridad, métricas) del código de negocio, aplicándolos declarativamente vía proxies.
- **Cómo lo implementa Spring**: proxies dinámicos — **JDK dynamic proxy** si el bean implementa una interfaz, **CGLIB** (subclassing) si no. Esto explica por qué `@Transactional`/`@Cacheable`/etc. no aplican en llamadas internas a `this`: el proxy envuelve el bean desde fuera, no intercepta llamadas internas.
- **Conceptos clave**: *Aspect* (el cross-cutting concern), *Advice* (qué hacer y cuándo: `@Before`, `@After`, `@Around`), *Pointcut* (expresión que dice a qué métodos aplica).

## Por qué importa más allá del examen

Este es exactamente el tipo de pregunta "fundamentos básicos" que se declaró como punto débil en [[Preparacion Entrevistas]] — la trampa del self-invocation en `@Transactional` es una de las preguntas trampa más comunes en entrevistas Java/Spring de nivel medio-senior.

Relacionado: [[Conocimiento Tecnico]] · [[Preparacion Entrevistas]] · [[SQL - Indices y Transacciones]] · [[Java - Concurrencia]]
