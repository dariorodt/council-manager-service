# Work tracker

Este archivo es la **fuente autoritativa** del estado de los procesos de diseño e implementación en vuelo. Cada fila enlaza a un documento de proceso con el contexto, propuesta, alcance y criterios de cierre. Si el estado o la prioridad cambian, se actualizan aquí; los documentos individuales no mantienen un estado paralelo.

## Procesos en vuelo

| ID | Tema | Estado | Siguiente paso | Documento |
| :---- | :---- | :---- | :---- | :---- |
| 02 | Unificación de entidades | `in_progress` | Reconciliar la propuesta con la decisión de no crear Periodo de ejecución y coordinar las relaciones presupuestarias con 03, usando el inventario del proceso 08. | [02 · Unificación de entidades](02-entity-unification.md) |
| 03 | Especificación de dominios | `pending` | Validar reglas y entidades propuestas para finanzas, contraloría social y comunicados. | [03 · Dominios incompletos](03-domain-specifications.md) |
| 04 | Multi-tenancy | `pending` | Confirmar estrategia de aislamiento y modelo de membresías de usuarios. | [04 · Arquitectura multi-tenant](04-multi-tenancy.md) |
| 05 | Almacenamiento documental | `pending` | Confirmar Object Storage privado y requisitos de acceso, integridad y retención. | [05 · Estrategia de storage](05-document-storage.md) |
| 06 | Auditoría | `pending` | Validar eventos auditables, controles de inmutabilidad y requisitos de retención. | [06 · Trazabilidad y auditoría](06-audit-trail.md) |
| 07 | Eventos y reservas | `pending` | Confirmar alcance de calendario, relación con asambleas/reuniones y regla de reservas concurrentes. | [07 · Módulo de eventos](07-community-events.md) |
| 08 | Conciliación del diseño con el origen | `pending` | Validar y priorizar el inventario de discrepancias entre el esquema original y los documentos de diseño, coordinando decisiones con 02–07. | [08 · Conciliación del diseño con el origen](08-design-source-reconciliation.md) |

## Estados

- `pending`: registrado, pero no se está trabajando activamente. Anotar el siguiente paso; si se pospone, indicar cuándo o bajo qué condición retomarlo.
- `in_progress`: se está trabajando activamente en diseño, implementación, revisión o preparación del envío.
- `blocked`: no puede avanzar por una dependencia o decisión pendiente. Registrar la causa y la acción concreta para desbloquearlo.
- `done`: entregado y enviado, o cerrado explícitamente. Registrar el resultado o motivo de cierre en el documento de proceso.

Los cambios de estado deben seguir el workflow de [01-process.md](01-process.md). Aprobación, revisión y shipping son pasos del proceso, no estados adicionales. Al cerrar un proceso, moverlo de “Procesos en vuelo” a “Procesos cerrados” y dejar el resultado en su documento.

## Procesos cerrados

Vacío por ahora.
