---
tags: [conocimiento-tecnico, patrones-diseno, solid]
---

# 🧱 Patrones de Diseño — Fundamentos

> Alimentado por [[Plan de Estudio - Julio 2026]] (semana 1-4). Ya tienes un caso real aplicado en el trabajo: el patrón Visitor en HUB — ver [[03-patrones-diseno]] y [[ADR-0001-patron-visitor-edi|ADR-0001]].

## Principios SOLID (base antes de los patrones)

- **S — Single Responsibility:** una clase, una razón para cambiar.
- **O — Open/Closed:** abierta a extensión, cerrada a modificación (añadir comportamiento sin tocar lo existente — es la ventaja central del patrón Visitor, por ejemplo).
- **L — Liskov Substitution:** una subclase debe poder sustituir a su clase base sin romper el comportamiento esperado.
- **I — Interface Segregation:** interfaces pequeñas y específicas en vez de una interfaz gigante que obliga a implementar métodos irrelevantes.
- **D — Dependency Inversion:** depender de abstracciones, no de implementaciones concretas — la base de la inyección de dependencias en Spring (ver [[Spring - Beans, Transacciones y AOP]]).

## Los 3 grupos de patrones (GoF)

### Creacionales — cómo se crean los objetos

| Patrón | Problema que resuelve |
|--------|------------------------|
| **Singleton** | Garantizar una única instancia global (ej. un pool de conexiones) — usar con cuidado, dificulta el testing si se abusa. |
| **Factory Method** | Delegar la creación de objetos a subclases en vez de usar `new` directamente — desacopla el código cliente de las clases concretas. |
| **Builder** | Construir objetos complejos paso a paso (muchos parámetros opcionales) sin constructores telescópicos. |

### Estructurales — cómo se componen las clases/objetos

| Patrón | Problema que resuelve |
|--------|------------------------|
| **Adapter** | Hacer compatibles dos interfaces incompatibles sin modificar ninguna — exactamente lo que hace HUB con cada proveedor externo (capa anticorrupción, ver [[01-vision-general]]). |
| **Facade** | Simplificar el acceso a un subsistema complejo con una interfaz única. |
| **Decorator** | Añadir responsabilidades a un objeto dinámicamente sin modificar su clase (alternativa a la herencia para extender comportamiento). |

### De comportamiento — cómo colaboran los objetos

| Patrón | Problema que resuelve |
|--------|------------------------|
| **Strategy** | Encapsular algoritmos intercambiables (ej. distintos builders de request según proveedor en HUB — ver [[03-patrones-diseno]], "Strategy/Factory" como patrón implícito). |
| **Observer** | Notificar a varios objetos cuando cambia el estado de otro, sin acoplarlos directamente (base conceptual de los eventos/pub-sub — ver [[AWS - Mensajeria]], fan-out de SNS). |
| **Command** | Encapsular una petición como objeto (permite colas, deshacer, logging de acciones). |
| **Visitor** | Aplicar la misma operación a una jerarquía de tipos distintos sin `instanceof` disperso — ya lo tienes documentado en detalle en [[ADR-0001-patron-visitor-edi]]. |

## Cómo se está aplicando ya (sin estudiarlo "en abstracto")

- **Visitor** → HUB, procesamiento de EDI V1/V2.
- **Adapter/ACL** → HUB, integración con N proveedores externos.
- **Strategy/Factory** → selección de builder/cliente según proveedor o país.
- El [[Plan de Estudio - Julio 2026]] añade cada semana un grupo nuevo (creacionales → estructurales → comportamiento) aplicado directamente al proyecto personal en curso.

## Preguntas típicas de entrevista

- ¿Cuándo usarías Strategy en vez de un `if/else` largo?
- ¿Qué diferencia hay entre Adapter y Facade? (Adapter hace compatible una interfaz existente; Facade simplifica el acceso a varias.)
- ¿Por qué Singleton es controvertido en testing? (estado global oculto, dificulta el aislamiento de tests).

Relacionado: [[Conocimiento Tecnico]] · [[Plan de Estudio - Julio 2026]] · [[03-patrones-diseno]] · [[System Design - Fundamentos]] · [[Preparacion Entrevistas]]
