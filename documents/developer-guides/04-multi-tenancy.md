# 04 · Arquitectura multi-tenant

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño / arquitectura
- **Problema:** falta definir el aislamiento entre varios Consejos Comunales en un despliegue SaaS.
- **Resultado esperado:** modelo de tenant, pertenencias, autorización, integridad y migración que garantice aislamiento.
- **Dependencias:** coordinar con 05 (metadatos y archivos) y 06 (eventos auditados por tenant).

## Brecha original

Definir la estrategia de aislamiento de datos para dar soporte SaaS a múltiples Consejos Comunales (aislamiento por esquema vs columna `tenant_id`).

## Contexto actual

El documento original plantea aislamiento por esquema o columna `tenant_id`. El repositorio configura PostgreSQL por defecto en `.env.example`, con alternativa MySQL/MariaDB; no se debe asumir que el aislamiento SaaS ya existe.

## Propuesta inicial — por validar

Usar esquema compartido con `tenant_id` obligatorio en registros propiedad del consejo. Mantener una identidad de usuario global con membresías por consejo y roles ligados a cada membresía. Derivar el tenant del contexto autenticado del servidor; nunca confiar en un `tenant_id` enviado sin autorización por el cliente. Aplicar scoping en consultas, autorización y restricciones únicas/FK.

Planificar una migración que asigne los datos existentes a un tenant inicial antes de imponer la columna obligatoria. Añadir pruebas que comprueben que usuarios de un consejo no pueden leer, modificar ni asociar registros de otro consejo. La administración global de plataforma debe ser explícita y auditada.

## Alcance y criterios de aceptación

- Definir entidad `Tenant`, altas/bajas y relación con miembros y usuarios.
- Definir roles por tenant, superadministración y cambios de contexto de consejo.
- Enumerar todas las entidades tenant-owned y sus claves/índices.
- Definir resolución de tenant para peticiones web, API, colas, tareas programadas y archivos.
- Especificar migración de datos actuales y estrategia de rollback.
- Añadir criterios de pruebas negativas de aislamiento, incluido acceso por ID directo.

## Preguntas abiertas

- ¿Puede un usuario pertenecer a varios consejos y cambiar de contexto en sesión?
- ¿Se requiere aislamiento reforzado de base de datos además del scoping de aplicación?
- ¿Cómo se gestionan exportaciones, backups, eliminación de un tenant y soporte global?
