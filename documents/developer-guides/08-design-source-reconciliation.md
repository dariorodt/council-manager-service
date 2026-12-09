# 08 · Conciliación del diseño con el documento de origen

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño
- **Problema:** el diseño vigente se ha actualizado por partes y contiene diferencias respecto al esquema original `Proyecto_Community_Leadership_Platform.txt`, además de discrepancias entre documentos de diseño y referencias cruzadas.
- **Resultado esperado:** inventariar todas las diferencias conocidas, decidir cuáles son requisitos originales, evoluciones intencionales o asuntos pendientes, y dejar los documentos de diseño coherentes entre sí y con las decisiones aprobadas.
- **Dependencias conocidas:** coordinar [02 · Unificación de entidades](02-entity-unification.md), [03 · Especificación de dominios](03-domain-specifications.md), [05 · Almacenamiento documental](05-document-storage.md), [06 · Auditoría](06-audit-trail.md) y [07 · Eventos y reservas](07-community-events.md).

## Contexto y línea base

El documento `Proyecto_Community_Leadership_Platform.txt`, proporcionado por el usuario, es un esquema inicial y tosco que originó el diseño. No está versionado en este repositorio. Debe compararse con [00-project_overview.md](../design-documents/00-project_overview.md), [01-domains.md](../design-documents/01-domains.md) y las guías de diseño activas.

La comparación identifica diferencias documentales, no prueba que el diseño original sea la decisión actual ni que las capacidades estén implementadas. Antes de resolver cada diferencia, comprobar el comportamiento real en el código y registrar explícitamente si se conserva el origen, se aprueba una evolución o se deja una decisión abierta.

## Alcance

### Incluye

- Mantener un registro completo de las diferencias ya detectadas entre origen, documentos de diseño y referencias entre procesos.
- Clasificar cada diferencia como contradicción, omisión, ambigüedad o evolución deliberada.
- Actualizar los documentos de diseño afectados después de aprobar las decisiones.
- Revisar dependencias con finanzas, almacenamiento, auditoría y eventos para evitar destinos o entidades obsoletas.

### No incluye

- Cambios de modelos, controladores, rutas, API, esquema o datos antes de aprobar el diseño correspondiente.
- Adoptar automáticamente cada detalle del esquema original: el origen es un borrador, no una especificación aprobada.
- Resolver en este documento el contenido detallado de procesos con alcance propio; sus decisiones se mantienen en sus guías individuales.

## Inventario de diferencias conocidas

### A. Proyectos y programas

La sección de dominios se corrigió para representar Proyecto como ciclo lineal y Programa como ciclo cíclico, sin una entidad intermedia `Periodo de ejecución`. Quedan por conciliar y validar:

1. **Proyecto:** completar la comparación de campos y relaciones del original: comité y función, responsables múltiples, fechas planificadas/reales, duración, avance, tareas, hitos, recursos y facturas.
2. **Tareas de proyecto y de actividad:** el origen usa el nombre `Task` en ambos contextos, pero describe campos y estados diferentes. No asumir que son una entidad común solo por compartir nombre.
3. **Hitos:** el Proyecto referencia hitos, y las reglas los sitúan dentro del rango de una tarea, pero el origen no especifica claramente la FK que identifica su propietario.
4. **Programa:** preservar los tipos `continuo`, `discreto` y `por_evento`; `fin_previsto` debe ser nulo para `continuo` y requerido para los otros dos. El origen enumera este campo como requerido sin expresar la condición en su lista de validación.
5. **Actividad:** pertenece directamente a Programa y tiene responsable, prioridad, estado, fechas, avance, ubicación, presupuestos, desviaciones/problemas, tareas, objetivos, gastos e ingresos. El origen exige `tipo` en una validación, aunque el campo enumerado es `prioridad`.
6. **Relaciones incompletas:** las reglas exigen función de comité para Programa/Actividad, pero las entidades no detallan `funcion_id`; Actividad lista sus tareas, pero la entidad Tarea no declara explícitamente la FK inversa a Actividad.
7. **Presupuesto de Programa:** la aclaración posterior distingue presupuesto original y presupuesto que cambia por ajustes. Se debe definir si se almacenan una línea base (`presupuesto_previsto`), un monto aprobado vigente y una ejecución real contable derivada del libro financiero. El esquema original no define campos presupuestarios en Programa; los importes de Actividad sí aparecen en el origen.
8. **Guía 02:** conserva la propuesta anterior de Periodo de ejecución y debe reconciliarse con la decisión de no añadir esa entidad. La sección de Finanzas de `01-domains.md` todavía enumera Periodo como destino presupuestario.

### B. Miembros, usuarios y permisos

- El origen exige que todo Usuario esté relacionado con un Miembro; el diseño actual admite la relación opcional y solo exige Miembro para usuarios operativos.
- El origen describe Permiso mediante entidad y acciones de lectura, actualización y eliminación; el diseño actual propone código, módulo y descripción, y no enumera las mismas acciones.
- Comparar campos de Miembro y cardinalidad Usuario–Miembro y decidir qué divergencias son evoluciones intencionales.

### C. Documentos y almacenamiento

- El origen exige guardar los archivos en Base64 y transcripciones MD o HTML; el diseño actual considera Base64 temporal, almacenamiento externo y sanitización de HTML.
- Comparar metadatos, extensiones y referencias a documentos entre los dos diseños y [05 · Almacenamiento documental](05-document-storage.md).
- Registrar como decisión explícita cualquier cambio del requisito de persistencia original; no revertir automáticamente la evolución propuesta para almacenamiento.

### D. Reuniones y asambleas

- El origen modela asistentes, asuntos, documentos y resoluciones para Asambleas y Reuniones; el diseño actual concentra varias relaciones en Asamblea y simplifica Reunión.
- Comparar tipos, unidad/comité, fechas previstas/reales y relaciones de asistencia, asuntos, documentos y resoluciones.
- Verificar qué requisitos originales se mantienen y cuáles cambiaron al separar las entidades en `01-domains.md`.

### E. Comités y funciones

- El origen contiene comité, responsable, estado, creación, funciones, miembros y documentos. El diseño actual añade aprobación explícita por acta y define `comite_id` en Función.
- El origen relaciona programas con comité y exige funciones para proyectos, programas y actividades, pero no define todas esas referencias en las entidades.
- Alinear relaciones inversas y cardinalidades entre Comité, Función, Proyecto, Programa y Actividad.

### F. Finanzas

- El origen define más atributos de Cuenta, Ingreso, Egreso y Asignación, incluyendo moneda, tipo, motivo, referencia, cuenta, destino, asignado y ejecutado.
- En el origen, Ingreso puede referenciar Programa y Asignación contempla Actividad, Programa, Proyecto o Evento. El diseño actual simplifica esos datos y refiere a Periodo de ejecución.
- Coordinar la definición del presupuesto de Programa y Actividad con [03 · Especificación de dominios](03-domain-specifications.md), distinguiendo presupuesto aprobado, ajustes, asignaciones, egresos y ejecución contable.
- Definir destinos con integridad referencial y sin dejar relaciones a entidades que se hayan descartado.

### G. Contraloría social

- El origen da pocos campos a Caso, Seguimiento y Auditoría; el diseño actual agrega estados, trazabilidad y dictamen. Determinar qué ampliaciones son evoluciones aprobadas.
- La interfaz original enumera Fortalezas, Oportunidades y Debilidades, sin Amenazas; el diseño actual propone los cuatro factores FODA. Confirmar y mantener una definición completa.
- Alinear inmutabilidad, programación/ejecución de auditorías, evidencias, responsables y documentos con [03] y [06 · Auditoría](06-audit-trail.md).

### H. Comunicados, eventos y visión general

- Comunicado coincide en lo esencial (asunto, motivo/fecha, contenido, resolución y documentos); revisar nombres, cardinalidad y requisitos pendientes.
- El origen menciona Eventos como módulo y destino de asignaciones, pero no especifica su entidad ni reglas. Conciliarlo con [07 · Eventos y reservas](07-community-events.md).
- Revisar que [00-project_overview.md](../design-documents/00-project_overview.md) describa el alcance acordado sin implicar estructuras compartidas que no hayan sido decididas.

## Criterios de aceptación

1. Cada diferencia del inventario tiene una decisión registrada: conservar del origen, aprobar como evolución, o dejar abierta con responsable y siguiente acción.
2. Las entidades, relaciones, estados y validaciones aprobados no se contradicen entre `00-project_overview.md`, `01-domains.md` y los procesos 02–07.
3. Las relaciones financieras apuntan únicamente a destinos acordados y usan una estrategia de integridad referencial explícita.
4. Las propuestas siguen identificadas como diseño hasta su aprobación e implementación; la documentación no afirma que estén implementadas.
5. Antes de implementar cualquier cambio, se documentan impacto sobre datos existentes, migración, compatibilidad y pruebas.

## Diseño y decisiones

- **Alternativas consideradas:** adoptar el origen completo; conservar el diseño actual; conciliar cada diferencia y aprobar explícitamente las evoluciones.
- **Propuesta recomendada:** conciliar diferencia por diferencia, usando el origen como referencia histórica y el código vigente como evidencia de implementación; no tratar ninguno como autoridad única sin decisión del dominio.
- **Decisiones aprobadas:** mantener tipos de Programa `continuo`, `discreto` y `por_evento`; eliminar `Periodo de ejecución` del diseño de Programa; `fin_previsto` es nulo para programas continuos y obligatorio para discretos y por evento. El diseño de presupuesto indicado en A.7 es una recomendación pendiente de aprobación.
- **Preguntas abiertas:** ¿se archivará una copia versionada del esquema de origen en el repositorio? ¿Qué divergencias existentes se consideran intencionales? ¿Cómo se separan línea base, presupuesto vigente y ejecución contable?

## Plan de trabajo

1. Validar el inventario frente al archivo de origen, los documentos actuales y el código relacionado.
2. Priorizar decisiones y asignar cada bloque a su proceso activo (02–07) cuando corresponda.
3. Aprobar las reglas de dominios y presupuesto aún abiertas.
4. Actualizar los documentos afectados y reconciliar relaciones cruzadas, incluyendo referencias obsoletas a Periodo de ejecución.
5. Revisar consistencia final y dejar las propuestas de implementación sujetas a aprobación independiente.

## Verificación

- **Pruebas / validaciones:** revisión de consistencia documental y referencias; pruebas de aplicación solo cuando se aprueben cambios de comportamiento.
- **Evidencia de resultados:** pendiente.

## Shipping y recuperación

- **Configuración / migraciones / despliegue:** fuera del alcance de esta conciliación de diseño; cualquier implementación requerirá migraciones nuevas y plan de compatibilidad.
- **Notas de versión:** no aplican hasta implementar.
- **Rollback o recuperación:** definir en cada proceso de implementación posterior.

## Registro de cambios del proceso

| Fecha | Actualización | Referencia |
| :---- | :---- | :---- |
