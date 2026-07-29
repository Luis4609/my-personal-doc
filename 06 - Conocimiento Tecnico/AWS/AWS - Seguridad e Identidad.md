---
tags: [conocimiento-tecnico, aws, dva-c02, seguridad, iam]
---

# ☁️ AWS — Seguridad e Identidad (IAM, Cognito)

## IAM (Identity and Access Management)

- **Principio base**: todo acceso en AWS pasa por una **policy** (documento JSON) que dice quién puede hacer qué sobre qué recurso, con qué condición. Por defecto, todo está denegado (deny implícito); un `Allow` explícito lo habilita, salvo que haya un `Deny` explícito (que siempre gana).
- **Users, Groups, Roles**:
  - **User**: identidad de una persona/servicio con credenciales propias (password o access keys) — evitar access keys de larga duración cuando sea posible.
  - **Role**: identidad temporal asumible (por un usuario, servicio AWS, o cuenta externa) — mecanismo preferido para que un servicio (ej. una Lambda o una task de ECS) acceda a otros recursos, sin credenciales embebidas.
  - **Group**: colección de users para aplicar policies en bloque.
- **Policy types**: **identity-based** (adjunta a user/group/role) vs **resource-based** (adjunta al recurso, ej. bucket policy de S3, permite dar acceso cross-account sin asumir un role).
- **Least privilege**: dar solo los permisos estrictamente necesarios — principio que examina mucho el DVA-C02 con escenarios de "qué policy mínima permite hacer X".
- **STS (Security Token Service)**: emite credenciales temporales al asumir un role (`AssumeRole`) — base de la federación y del acceso cross-account.

## Cognito

- **User Pools**: directorio de usuarios de la aplicación (sign-up/sign-in, MFA, recuperación de contraseña) — emite JWT tokens tras autenticar. Se integra directamente como autorizador en API Gateway.
- **Identity Pools (Federated Identities)**: da a usuarios (autenticados vía User Pool, o proveedores externos como Google/Facebook, o anónimos) **credenciales temporales de AWS** para acceder directamente a servicios como S3 o DynamoDB desde el cliente, sin pasar por un backend intermedio.
- **Diferencia clave para el examen**: User Pools = *quién eres* (autenticación); Identity Pools = *qué puedes tocar en AWS* (autorización con credenciales temporales).

## Relación con lo que ya conoces del trabajo

Los conceptos de rol asumible + credenciales temporales + least privilege son el equivalente cloud de decisiones de seguridad que ya aparecen en el trabajo real: Managed Identity vs connection string/SAS para Azure Blob Storage en [[ADR-0004-azure-blob-storage]] es exactamente el mismo dilema (identidad gestionada vs. secreto de larga duración).

Relacionado: [[Conocimiento Tecnico]] · [[Certificacion AWS Developer]] · [[ADR-0004-azure-blob-storage]]
