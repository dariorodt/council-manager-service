# Workflow de procesos de implementación

Este workflow cubre adiciones de características, trabajo correctivo y otras modificaciones de producto desde su sumisión hasta su shipping. El [work tracker](00-work_tracker.md) es la fuente autoritativa para estados, prioridad y siguiente acción. Todo proceso con trabajo en vuelo debe tener una fila en el tracker y un documento individual creado desde la plantilla de este archivo.

## 1. Sumisión

1. Registrar fecha de sumisión, solicitante/área afectada, problema o necesidad y resultado esperado.
2. Asignar como identificador de proceso el prefijo numérico del documento (`nn`), usando el siguiente número disponible.
3. Crear un archivo `nn-specific_topic.md` en `developer-guides/`, donde `nn` es un número disponible y estable.
4. Añadir una fila a `00-work_tracker.md` con estado `pending`, enlace al proceso y siguiente paso.
5. Clasificar el trabajo (característica, correctivo, diseño u otro) y anotar prioridad y dependencias conocidas.

No se comienza la implementación solo porque se haya registrado una solicitud.

## 2. Triage

Revisar impacto, urgencia, alcance, riesgos, dependencias y criterios de aceptación. En un proyecto de una persona, basta con registrar la decisión y el siguiente paso. Si se pospone, mantener `pending` e indicar cuándo o bajo qué condición retomarlo. Si se descarta, documentar el motivo y cerrar el proceso como `done`. Si falta información o una dependencia impide avanzar, usar `blocked` y anotar la pregunta o acción concreta.

Cuando empiece el trabajo activo de análisis o diseño, actualizar el estado a `in_progress`.

## 3. Diseño y aprobación

1. Inspeccionar el comportamiento actual y los patrones relacionados en código, datos, rutas, autorización y pruebas.
2. Definir alcance incluido y excluido, reglas de negocio, modelo de datos, permisos, errores, migración y compatibilidad cuando corresponda.
3. Comparar alternativas relevantes y registrar la opción recomendada, los motivos y las decisiones aún abiertas.
4. Acordar criterios de aceptación verificables y dependencias.
5. Actualizar documentos de diseño afectados. No presentar una propuesta como funcionalidad implementada.

Registrar las decisiones aprobadas y los criterios de aceptación en el documento del proceso. No iniciar cambios de aplicación antes de aprobar el alcance y el diseño, salvo que se autorice explícitamente un trabajo urgente; en ese caso se documentan la excepción y la revisión posterior. La aprobación es una decisión documentada, no un estado del tracker.

## 4. Implementación

1. Implementar el alcance aprobado con cambios pequeños y siguiendo los patrones existentes.
2. Mantener coherentes modelos, validación, autorización, controladores, migraciones y documentación.
3. Para cambios de esquema, crear una migración nueva; no editar migraciones que puedan haberse ejecutado.
4. Añadir o actualizar pruebas para el comportamiento introducido o corregido.
5. Mantener el tracker actualizado, incluyendo bloqueos y próximos pasos.

Al empezar el trabajo activo, mover el estado a `in_progress`. Si no puede continuar, cambiar a `blocked` e indicar cómo desbloquearlo.

## 5. Verificación y revisión

Ejecutar pruebas focalizadas y los validadores aplicables; para este repositorio, ejecutar `composer test` y, si se modifican JavaScript, CSS o vistas con activos compilados, también `npm run build`. Revisar el diff, los criterios de aceptación, seguridad de datos, autorización, migraciones y documentación.

La revisión y la preparación para el envío siguen bajo `in_progress`. Resolver hallazgos antes de desplegar. Si una verificación falla, corregirla o registrar claramente el bloqueo; no declarar el proceso listo sin evidencia.

## 6. Preparación y shipping

Antes del despliegue, confirmar los criterios de aceptación, las pruebas, las migraciones, la configuración requerida, las notas de versión y el procedimiento de recuperación o rollback cuando aplique.

Después de desplegar o completar el cambio:

1. Confirmar el resultado en el entorno destino y registrar cualquier incidencia.
2. Actualizar documentación operativa y de diseño afectada.
3. Anotar en el documento de proceso el resumen del cambio y enlaces relevantes (PR, commit o release, si existen).
4. Actualizar `00-work_tracker.md` a `done`, moverlo a “Procesos cerrados” y registrar el resultado en su documento.

Un proceso no está `done` solo por estar implementado o aprobado para despliegue; debe haberse enviado o cerrado explícitamente.

## Plantilla para un documento de proceso nuevo

Copiar la siguiente plantilla en el archivo `nn-specific_topic.md`. El estado vigente se mantiene únicamente en `00-work_tracker.md`.

```markdown
# <ID> · <Título del proceso>

> Estado: consultar `00-work_tracker.md` (no mantener un estado duplicado aquí).

## Sumisión

- **Fecha de sumisión:**
- **Tipo:** característica | correctivo | diseño | otro
- **Solicitante / área afectada:**
- **Problema o necesidad:**
- **Resultado esperado:**
- **Prioridad y motivo:**
- **Dependencias conocidas:**

## Contexto y comportamiento actual

Describe el comportamiento observado y enlaza código o documentación relevante.

## Alcance

### Incluye

-

### No incluye

-

## Requisitos y criterios de aceptación

1.

## Diseño y decisiones

- **Alternativas consideradas:**
- **Propuesta recomendada:**
- **Decisiones aprobadas y por quién:**
- **Preguntas abiertas:**

## Plan de implementación

1.

## Verificación

- **Pruebas / validaciones:**
- **Evidencia de resultados:**

## Shipping y recuperación

- **Configuración / migraciones / despliegue:**
- **Notas de versión:**
- **Rollback o recuperación:**

## Registro de cambios del proceso

| Fecha | Actualización | Referencia |
| :---- | :---- | :---- |
```
