---
tags: [conocimiento-tecnico, aws, dva-c02, iac, observabilidad]
---

# ☁️ AWS — Despliegue y Observabilidad (CloudFormation/SAM, CloudWatch)

## CloudFormation

- **Infrastructure as Code**: describes recursos AWS en una plantilla (YAML/JSON) declarativa; CloudFormation calcula el plan de cambios y lo aplica.
- **Stack**: conjunto de recursos gestionados como una unidad — crear/actualizar/borrar el stack crea/actualiza/borra todos sus recursos.
- **Change sets**: previsualizar qué va a cambiar antes de aplicar una actualización — evita sorpresas en producción.
- **Rollback automático**: si falla la creación/actualización, CloudFormation revierte al estado anterior por defecto.
- **Nested stacks / Cross-stack references**: reutilizar plantillas y compartir valores (`Export`/`Fn::ImportValue`) entre stacks.

## SAM (Serverless Application Model)

- **Extensión de CloudFormation** con sintaxis simplificada para recursos serverless (`AWS::Serverless::Function`, `AWS::Serverless::Api`). `sam build` + `sam deploy` empaquetan y despliegan; `sam local` permite invocar Lambdas localmente para probarlas sin desplegar.
- Es el punto de entrada natural para pasar de "sé usar la consola de Lambda" a "despliego serverless con IaC" — parte central de las labs del curso DVA-C02.

## CloudWatch

- **Metrics**: series temporales (invocaciones, duración, errores de Lambda; CPU/memoria de ECS; latencia de API Gateway...). Se pueden crear métricas custom desde la aplicación.
- **Alarms**: disparan una acción (notificación SNS, Auto Scaling) cuando una métrica cruza un umbral durante N periodos.
- **Logs**: Log Groups/Streams — Lambda, ECS y la mayoría de servicios envían logs automáticamente si el rol de ejecución tiene permiso. **Logs Insights** permite consultarlos con un lenguaje tipo query.
- **X-Ray**: tracing distribuido — sigue una request a través de varios servicios (API Gateway → Lambda → DynamoDB, por ejemplo) para ver dónde se va la latencia. Es el equivalente AWS-nativo a lo que Grafana/Loki cubren en el proyecto de [[ADR-001-agent-resolution-architecture|resolución automática de pedidos bloqueados]].

## Por qué importa para el trabajo, no solo para el examen

La pregunta abierta en [[04-stack-tecnologico|el stack de HUB]] sobre observabilidad ("¿qué stack: Prometheus/Grafana, ELK, App Insights?") es exactamente lo que CloudWatch + X-Ray resuelven en AWS — tener el vocabulario claro (metrics vs logs vs traces) ayuda a hacer esa pregunta con más precisión, sea cual sea la nube.

Relacionado: [[Conocimiento Tecnico]] · [[Certificacion AWS Developer]] · [[04-stack-tecnologico]] · [[ADR-001-agent-resolution-architecture]]
