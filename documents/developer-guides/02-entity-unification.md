# 02 · Unificación de entidades

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño
- **Problema:** proyectos y programas describen estructuras de ejecución solapadas (`Tarea`, `Recurso`, `Factura`/`Gasto`, `Proveedor`) sin un modelo común explícito.
- **Resultado esperado:** modelo coherente que reutilice entidades operativas sin perder las diferencias entre proyectos y programas.
- **Dependencias:** coordinar con 03 para que el modelo común sea compatible con presupuestos y movimientos financieros.

## Brecha original

Consolidar las entidades redundantes entre `Proyectos` y `Programas` (`Tarea`, `Recurso`, `Factura`/`Gasto`, `Proveedor`) mediante un modelo estandarizado o relaciones polimórficas.

## Contexto actual

El diseño describe tareas y recursos dentro de proyectos, y actividades, tareas y gastos dentro de programas. En el código actual, [Project](../../app/Models/Project.php) tiene tareas e hitos, [Task](../../app/Models/Task.php) pertenece a proyecto, y [Program](../../app/Models/Program.php) no define las mismas relaciones.

## Propuesta inicial — por validar

Mantener `Program` como agrupador de objetivos y actividades y conservar `Project` como iniciativa independiente. Introducir un concepto relacional común de unidad ejecutable (por ejemplo, `Initiative`) que pueda representar un proyecto o una actividad de programa. Sus campos comunes incluirían comité, función, nombre, descripción, fechas, estado y presupuesto; una actividad sería hija de un programa. Las tareas apuntarían a una unidad ejecutable mediante una FK normal.

Reutilizar recursos y proveedores donde corresponda, pero mantener facturas, gastos y movimientos contables como conceptos distintos. Evitar relaciones polimórficas para relaciones de dominio que requieren integridad referencial en base de datos.

## Alcance y criterios de aceptación

- Definir qué entidades son comunes y cuáles permanecen específicas.
- Definir la jerarquía entre programa, actividad, proyecto y tarea.
- Resolver cómo se asignan responsables, comités y funciones.
- Definir relaciones de recurso, proveedor, factura, gasto y documentos sin confundir gastos con movimientos de cuenta.
- Elegir una estrategia con integridad referencial y especificar restricciones y transiciones.
- Documentar migración de los registros existentes antes de implementar.

## Preguntas abiertas

- ¿Proyecto y actividad deben ser tipos de una tabla común o entidades independientes relacionadas por una entidad ejecutable?
- ¿Puede una actividad depender de más de una función o comité?
- ¿Las facturas se vinculan a una tarea, iniciativa, recurso o combinación definida?
