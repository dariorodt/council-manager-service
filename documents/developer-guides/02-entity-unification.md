# 02 · Unificación de entidades

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño
- **Problema:** el diseño original propone consolidar entidades de proyectos y programas basándose en similitudes operativas, pero ambos dominios tienen ciclos de vida distintos.
- **Resultado esperado:** decidir qué entidades deben permanecer separadas y qué conceptos pueden reutilizarse sin mezclar sus reglas ni debilitar la integridad referencial.
- **Dependencias:** coordinar presupuestos y movimientos financieros con 03; considerar documentos según 05.

## Brecha revisada

Determinar si Programa y Proyecto, sus actividades y sus entidades operativas deben compartir estructuras. La coincidencia de nombres o campos no basta para justificar una entidad común: la decisión debe considerar propósito, propiedad, ciclo de vida, reglas y relaciones.

## Contexto actual

El código no implementa una entidad común de iniciativa. [Program](../../app/Models/Program.php) es un registro básico con nombre, descripción, estado, fechas de inicio/fin y presupuesto; no declara relaciones con objetivos, actividades o tareas. [Project](../../app/Models/Project.php) tiene comité y función, fechas planificadas y reales, estado y avance, además de tareas e hitos. [Task](../../app/Models/Task.php) pertenece exclusivamente a un proyecto y de ella dependen [Resource](../../app/Models/Resource.php) e [Invoice](../../app/Models/Invoice.php).

Por tanto, el modelo actual no demuestra que esas relaciones puedan compartirse. Además, `Program.end_date` existe hoy, pero contradice el ciclo continuo que se propone para el dominio; es comportamiento/modelo actual, no una regla que deba conservarse automáticamente.

El diseño previo de [dominios](../design-documents/01-domains.md) distinguía programas continuos y discretos y definía actividades con tareas y gastos, pero no especificaba ejecuciones reiniciables. Esta revisión reemplaza esa clasificación por la distinción de ciclo de vida siguiente.

## Diferencia de ciclo de vida

| Aspecto | Proyecto | Programa |
| :---- | :---- | :---- |
| Propósito | Lograr un resultado específico y finito, como construir la farmacia comunal. | Mantener un resultado o servicio a lo largo del tiempo, como entregar mensualmente medicamentos para padecimientos crónicos. |
| Horizonte | Tiene inicio y final previsto; termina al lograr el propósito o cancelarse. | No tiene una fecha final de negocio prevista. Que una ejecución se detenga no significa que el propósito continuo haya terminado. |
| Interrupción y reinicio | Una suspensión afecta la ejecución de ese proyecto; no crea por sí misma otro proyecto. | Cada periodo de prestación/ejecución tiene límites propios. Una pausa por falta de recursos puede terminar un periodo y el reinicio iniciar otro bajo el mismo programa. |
| Estructura | Proyecto → tareas y hitos propios. | Programa → objetivos persistentes → periodos de ejecución → actividades del periodo. |
| Cierre | Completar o cancelar el proyecto es terminal para esa iniciativa. | Completar un periodo no completa el programa. Un cierre definitivo del programa debe distinguirse de una pausa reanudable. |

Los estados y transiciones concretos —incluida la diferencia entre programa pausado, periodo interrumpido y programa cerrado definitivamente— requieren validación de negocio. No se debe reutilizar automáticamente el mismo enum de estado en ambos dominios.

## Alternativas consideradas

1. **Unificar proyecto y programa bajo una entidad `Initiative` o tabla común:** no recomendado. Una fecha de fin, estados terminales, avance, hitos y tareas de proyecto no describen necesariamente al programa continuo. Los campos opcionales y reglas condicionadas por tipo producirían un agregado genérico que conoce ambos ciclos de vida, aumentando acoplamiento en validación, autorización, consultas y migraciones.
2. **Usar relaciones polimórficas para tareas, recursos, facturas o gastos:** no recomendado como solución general. Un `type/id` no da una FK normal hacia ambos padres, y hace más difícil garantizar que las relaciones, permisos y borrados sean válidos.
3. **Mantener los agregados independientes y reutilizar únicamente conceptos con semántica y reglas iguales:** recomendado. Programa, periodo, actividad y Proyecto conservan relaciones explícitas; cualquier reutilización se decide entidad por entidad y no convierte a Proyecto y Programa en tipos de una misma iniciativa.

## Propuesta recomendada

### Agregados y jerarquía

- **Proyecto:** entidad finita y autónoma. Conserva sus tareas, hitos, responsables, comité y función, con relaciones de clave foránea explícitas.
- **Programa:** entidad persistente que representa el propósito/servicio continuo. No requiere fecha de finalización para expresar su horizonte de negocio.
- **Periodo de ejecución del programa:** entidad propuesta, hija de Programa, con un intervalo acotado y su propio presupuesto/estado de ejecución. Permite representar, por ejemplo, cada ciclo mensual, la interrupción de un ciclo y el reinicio posterior sin duplicar el programa.
- **Actividad:** entidad específica del dominio de programas, perteneciente a un periodo de ejecución y vinculada a la función responsable. Las actividades, tareas y gastos de un periodo no son proyectos por el solo hecho de tener fechas o presupuesto.
- **Objetivo:** permanece ligado al Programa; sus metas pueden persistir entre periodos y medirse a lo largo de varias ejecuciones.

Este límite evita asignar artificialmente una fecha de fin al Programa o tratar cada repetición de su servicio como un nuevo Proyecto. No prescribe todavía nombres de tablas, campos finales ni una máquina de estados completa.

### Reutilización por entidad

| Concepto | Recomendación | Motivo / condición |
| :---- | :---- | :---- |
| Programa y Proyecto | Separados; no introducir una tabla base `Initiative`. | Su propósito y cierre son distintos. Los campos comunes como nombre, descripción o presupuesto no son evidencia suficiente de identidad. |
| Actividad y Proyecto | Separados. | La actividad está dentro de un programa/periodo; el proyecto tiene un resultado finito y un ciclo propio. |
| Tarea | No unificar todavía. | La implementación actual solo la vincula a Proyecto. Solo considerar una representación compartida si se demuestra que las tareas de ambos contextos tienen las mismas reglas, jerarquía, responsables y ciclo de vida, y se diseña una propiedad con FKs e invariantes verificables. |
| Recursos | Reutilizar un catálogo o entidad de inventario si describe el mismo recurso real; mantener separada su asignación/consumo por contexto si cambian las reglas. | El recurso planificado para una tarea y el gasto de una actividad no son necesariamente la misma entidad. |
| Proveedor | Puede ser un registro común de proveedor si la identidad y los datos de contacto son comunes. | La relación al proveedor debe apuntar desde conceptos financieros explícitos, no desde un padre polimórfico genérico. |
| Factura y gasto | Mantener conceptos distintos; no equiparar factura con gasto ni con movimiento contable. | Una factura documenta una obligación o comprobante; un gasto es una clasificación/registro de ejecución, y el egreso es el movimiento de dinero. Las relaciones y conciliación se concretan en 03. |
| Documentos | Reutilizar el registro documental cuando corresponda, con relaciones explícitas y reglas de acceso por dominio. | Compartir almacenamiento no exige compartir el agregado propietario. Evitar una asociación polimórfica sin integridad si el esquema requiere FKs. |
| Comité, función y miembro | Referenciar las entidades existentes desde cada dominio mediante relaciones explícitas. | La existencia de referencias comunes no unifica los ciclos de vida de sus iniciativas. Debe definirse si Programa y Periodo pertenecen a comité/función y cómo se asignan responsables. |
| Presupuesto | No asumir un único presupuesto intercambiable. | Distinguir, como mínimo, asignación al Proyecto y presupuesto por periodo de ejecución; decidir aparte si el Programa tiene un techo pluriperiodo. Coordinar con 03. |

### Persistencia e integridad

Mantener tablas y claves foráneas explícitas para Proyecto, Programa, Periodo de ejecución y Actividad. Las relaciones subordinadas deben apuntar a su propietario de dominio mediante FKs normales. No guardar un padre genérico `type/id` únicamente para eliminar duplicación.

Si más adelante se confirma que una entidad operativa puede ser común, aprobar primero sus invariantes, dueño y ciclo de vida; después elegir una estructura que preserve integridad referencial (por ejemplo, una relación común con propiedad explícita y restricciones verificables). Si no puede expresarse sin padres opcionales ambiguos o sin perder FKs, mantener tablas específicas es preferible a abstraerla.

## Alcance y criterios de aceptación

- Explicar por qué Proyecto es finito y Programa continuo, incluyendo pausa y reinicio.
- Definir Programa → Periodo → Actividad y distinguirlo de Proyecto → Tarea/Hito.
- Recomendar qué conceptos permanecen separados y bajo qué condición se justificaría compartirlos.
- Evitar que factura, gasto, recurso y movimiento contable se traten como sinónimos.
- Preservar FKs explícitas y especificar que ninguna propuesta de tabla común debe rebajar integridad o validación.
- Identificar las reglas de responsables, comité/función, estados, presupuestos y documentos que requieren decisión antes de implementar.
- Antes de cualquier implementación, definir una migración de los registros existentes y cómo comprobar que conserva propietarios, tareas, recursos, facturas y montos.

## Preguntas abiertas para aprobación de diseño

- ¿Qué estados y transiciones distinguen pausa reanudable, periodo completado y cierre definitivo del programa?
- ¿Las actividades pertenecen siempre a un periodo de ejecución y cuál es su relación exacta con las funciones del comité?
- ¿Programa tiene un presupuesto total/pluriperiodo además del presupuesto de cada periodo? ¿Cómo se refleja en asignaciones y movimientos definidos en 03?
- ¿Qué datos de responsables, comité y función pertenecen al Programa, al Periodo, a la Actividad o a más de uno?
- ¿Las tareas de Actividad tienen reglas suficientemente idénticas a las tareas de Proyecto para justificar reutilización, o se mantienen separadas?
- ¿Qué relaciones explícitas necesita Documento con proyectos, programas, actividades, facturas y comprobantes?
- ¿Cómo se migrarán los datos actuales si se aprueban nuevos periodos o relaciones para Programa?
