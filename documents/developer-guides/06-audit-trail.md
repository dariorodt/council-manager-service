# 06 · Trazabilidad y auditoría

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño / arquitectura
- **Problema:** se necesitan registros resistentes a alteración para respaldar restricciones de inmutabilidad en asambleas, documentos y casos.
- **Resultado esperado:** especificar eventos auditables, controles de escritura/lectura, retención y uso en investigaciones.
- **Dependencias:** 04 para segmentación por consejo; 05 para hashes y ciclo de vida documental.

## Brecha original

Diseñar el esquema de logs de auditoría inmutables (append-only audit trail) para respaldar las restricciones de no eliminación en Asambleas, Documentos y Casos. Cualquier afirmación de validez legal queda sujeta a revisión normativa.

## Contexto actual

El diseño establece inmutabilidad de asambleas y casos, pero no define un esquema centralizado ni el mecanismo para registrar quién ejecutó una acción.

## Propuesta inicial — por validar

Crear un registro de auditoría append-only separado de logs técnicos. Cada evento incluiría tenant, actor, acción, tipo e identificador del objeto, fecha UTC, identificador de correlación, motivo cuando aplique y cambios relevantes antes/después, minimizando datos personales. Generar el evento en la misma transacción que el cambio de negocio. Prohibir la actualización y eliminación de eventos desde la aplicación; corregir mediante eventos compensatorios.

Restringir la lectura a roles autorizados y exportar copias protegidas fuera de la base principal si los requisitos lo justifican. Un hash encadenado puede detectar alteraciones, pero no sustituye controles operativos ni por sí solo demuestra cumplimiento legal. La retención y valor probatorio requieren revisión normativa local.

## Alcance y criterios de aceptación

- Definir eventos auditables, campos, actor de sistema y eventos sin usuario.
- Definir cómo se registran cambios, cierres, anulaciones y acciones compensatorias.
- Definir controles contra edición/borrado y acceso a los registros.
- Excluir credenciales, tokens y contenido sensible innecesario.
- Definir retención, exportación, backups y monitoreo de integridad.
- Probar atomicidad del evento con la operación de negocio y el aislamiento por tenant.

## Preguntas abiertas

- ¿Qué acciones y entidades requieren auditoría desde el primer release?
- ¿Qué periodo de conservación exige el reglamento aplicable?
- ¿Se requiere evidencia exportable o firma/sello de tiempo externo?
