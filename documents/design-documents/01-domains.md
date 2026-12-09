# Dominios, entidades y reglas de negocio

Este documento reúne el modelo de dominio del diseño original. Las definiciones siguen siendo propuestas hasta que se validen; consulta [00-project_overview.md](00-project_overview.md) para el alcance y [developer-guides/00-work_tracker.md](../developer-guides/00-work_tracker.md) para el estado autoritativo de las brechas.

## 1. Miembros y control de acceso

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Usuario** | `id`, `username`, `password_hash`, `correo`, `estado` | String, Hash | Tiene 1 `Miembro` (opcional), N `Roles` |
| **Rol** | `id`, `nombre`, `descripcion` | String | Posee N `Permisos`, asignado a N `Usuarios` |
| **Permiso** | `id`, `codigo`, `modulo`, `descripcion` | String | Pertenece a N `Roles` |
| **Miembro** | `id`, `nombre`, `apellido`, `documento_identidad`, `fecha_nacimiento`, `correo`, `telefono`, `direccion`, `unidad`, `fecha_inicio_membresia`, `fecha_fin_membresia`, `estado` | String, Date, Enum | Asociado a 1 `Usuario` (opcional), pertenece a 1 `Unidad` |

### Reglas

1. **Administrador inicial:** se creará por defecto un usuario `superadmin` en el proceso de inicialización con acceso total a los módulos.
2. **Delegación de permisos:** solo `superadmin` puede crear usuarios con rol `administrador`.
3. **Acreditación de miembros:** la creación de un `Miembro` requiere vincular un documento de nombramiento oficial aprobado en asamblea.
4. **Vinculación miembro-usuario:** relación 1:1 opcional entre `Miembro` y `Usuario`. Un miembro no requiere credenciales, pero todo usuario operativo debe vincularse a un miembro del padrón.

### Validaciones

- Todos los campos de datos personales son requeridos.
- Documento de identidad (cédula/pasaporte): `^(V|E|P)-[1-9]\d{6,7}$`.
- Teléfono local: `^\d{4}-\d{3}\.\d{4}$`.

## 2. Gestión documental

### Entidad

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Documento** | `id`, `nombre`, `extension`, `descripcion`, `transcripcion`, `url`, `tamano_bytes` | String, Text, Enum | Referenciado por `Asamblea`, `Comité` y `Finanzas` |

### Reglas y validaciones

1. La transcripción almacenada debe cumplir sintaxis Markdown o ser HTML sanitizado contra XSS.
2. Se admite Base64 temporalmente para transferencia y vista previa. Se debe evaluar su impacto frente a Object Storage; véase [05](../developer-guides/05-document-storage.md).
3. Extensiones permitidas: `pdf`, `epub`, `jpeg`, `png` (en minúsculas).
4. Campos requeridos: `nombre`, `extension`, `url`.
5. Validar sintaxis de transcripciones Markdown/HTML y formato URI estándar para `url`.

## 3. Reuniones y asambleas

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Asamblea** | `id`, `correlativo`, `tipo`, `estado`, `inicio_previsto`, `inicio_real`, `fin_real`, `lugar` | String, Enum, DateTime | Contiene N `Asuntos`, N `Asistentes`, N `Resoluciones` |
| **Reunión** | `id`, `titulo`, `fecha_programada`, `estado`, `observaciones` | String, DateTime, Enum | Pertenece a 1 `Comité` o `Unidad` |
| **Asistente** | `id`, `asamblea_id`, `miembro_id`, `hora_registro`, `es_vocero` | String, DateTime, Boolean | Vincula 1 `Miembro` con 1 `Asamblea` |
| **Asunto** | `id`, `asamblea_id`, `orden_numero`, `titulo`, `descripcion` | String, Integer, Text | Pertenece a 1 `Asamblea` |
| **Resolución** | `id`, `asamblea_id`, `asunto_id`, `codigo`, `descripcion`, `votos_favor`, `votos_contra`, `abstenciones` | String, Integer, Text | Pertenece a 1 `Asamblea` y opcionalmente a 1 `Asunto` |

### Reglas

1. La numeración de asambleas es estrictamente correlativa y continua.
2. Al cerrar una asamblea (`finalizada`), sus datos, asistencias, asuntos y resoluciones son inmutables. No se editan ni eliminan; una anulación o modificación requiere una nueva asamblea.
3. Una asamblea con correlativo superior no puede tener fecha anterior a otra de correlativo menor.
4. Toda asistencia se valida contra el censo comunitario activo.
5. `inicio_previsto` (convocatoria) e `inicio_real` (apertura por quorum) se registran por separado.

### Validaciones

- Los campos requeridos de cada entidad son obligatorios.
- Correlativo: `YYYYmmDD-XXXX` (ejemplo: `20241025-0001`).
- Valores predeterminados: `correlativo` autoincremental por año, `tipo` `General`, `estado` `programada`.

## 4. Comités

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Comité** | `id`, `nombre`, `responsable_id`, `estado`, `fecha_creacion`, `acta_aprobacion_id` | String, Enum, Date | Posee N `Funciones`, N `Miembros`, N `Proyectos` |
| **Función** | `id`, `comite_id`, `nombre`, `descripcion`, `ref_acta` | String, Text | Pertenece a 1 `Comité`, vinculada a N `Proyectos` |

### Reglas y validaciones

1. Un comité requiere un documento de acta de asamblea que certifique su aprobación.
2. Proyectos, programas y actividades de un comité se vinculan explícitamente a sus funciones registradas, según su propietario y alcance.
3. `Comité`: `nombre`, `responsable_id`, `estado` y `acta_aprobacion_id` son requeridos. Estados: `creado`, `en_funciones`, `suspendido`.
4. `Función`: `nombre` y `comite_id` son requeridos.

## 5. Proyectos

Un Proyecto es una iniciativa lineal con un resultado finito: se planifica, se ejecuta y termina al alcanzar su propósito o cancelarse. Su estado y fechas corresponden al ciclo de vida del propio Proyecto; no se intercala una entidad genérica de ejecución entre Proyecto y sus tareas.

```text
+----------------+       1:N       +----------------+       1:N       +----------------+
|    Proyecto    |---------------->|     Tarea      |---------------->|    Recurso     |
+----------------+                 +----------------+                 +----------------+
        | 1:N                              | 1:N (Jerárquico)
        v                                  v
+----------------+                 +----------------+
|      Hito      |                 | Tarea Maestra  |
+----------------+                 +----------------+
```

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Proyecto** | `id`, `comite_id`, `funcion_id`, `nombre`, `descripcion`, `estado`, `inicio_previsto`, `inicio_real`, `fin_previsto`, `duracion`, `fin_real`, `responsables`, `avance` | String, DateTime, Duration, Enum, Percentage | Pertenece a `Comité` y `Función`; se relaciona con N `Miembros` responsables, N `Tareas` y N `Hitos` |
| **Tarea de proyecto** | `id`, `proyecto_id`, `tarea_maestra_id`, `nombre`, `descripcion`, `inicio_previsto`, `inicio_real`, `duracion`, `vencimiento`, `fin_previsto`, `fin_real`, `presupuesto`, `estado`, `responsable_id`, `avance` | String, DateTime, Duration, Decimal, Enum, Percentage | Pertenece a `Proyecto`, puede tener una tarea maestra y N subtareas, N `Recursos` y N `Facturas` |
| **Hito** | `id`, `nombre`, `descripcion`, `fecha` | String, Text, DateTime | Forma parte de los hitos de un `Proyecto`; la relación explícita desde Hito no está detallada en el diseño original |
| **Recurso de proyecto** | `id`, `nombre`, `tipo`, `descripcion`, `cantidad`, `unidad`, `costo_unitario`, `costo_total`, `estado` | String, Enum, Decimal | Asignado a una `Tarea de proyecto` |
| **Factura** | `id`, `numero`, `fecha`, `descripcion`, `proveedor`, `total`, `estado`, `documento_id` | String, Date, Decimal, Enum | Pertenece a una `Tarea de proyecto`; puede referenciar un `Documento` |

### Reglas

1. Estados de Proyecto: `programado`, `en_ejecución`, `suspendido`, `completado`, `cancelado`.
2. Todo Proyecto se vincula a una función del comité; sus responsables deben pertenecer al comité correspondiente. El diseño usa una lista de responsables, pero la regla de validación no precisa si debe haber uno o varios.
3. Las tareas son jerárquicas y tienen responsable, fechas y avance propios. El cálculo exacto de avance y los estados de tarea requieren reconciliar la lista de estados con las reglas del archivo original.
4. El diseño original exige que la fecha del Hito quede dentro del periodo de una tarea, pero no especifica una FK del Hito a esa tarea; esa relación debe precisarse antes de implementarla.

### Validaciones

- El Proyecto requiere comité, nombre, descripción, fechas previstas, responsables y tareas.
- La Tarea requiere Proyecto, nombre, descripción, fechas y responsable; si `tarea_maestra_id` puede ser nulo para tareas raíz debe aclararse, ya que el diseño original lo enumera como requerido.
- RIF: `^[VEJPG]-\d{8}-\d$`.

## 6. Programas y actividades

Un Programa tiene un ciclo de vida cíclico, distinto del ciclo lineal de un Proyecto. Se conservan los tipos `continuo`, `discreto` y `por_evento`: el tipo determina si se espera una fecha de fin. Las pausas y reanudaciones pertenecen al ciclo del Programa; el diseño no introduce una entidad `Periodo de ejecución`. Las actividades, que sí tienen fechas y estados propios, se relacionan directamente con el Programa.

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Programa** | `id`, `comite_id`, `responsables`, `nombre`, `descripcion`, `tipo`, `estado`, `inicio_previsto`, `inicio_real`, `fin_previsto`, `fin_real`, `presupuesto_previsto`, `presupuesto_vigente`, `presupuesto_ejecutado` | String, DateTime, Enum, Decimal | Pertenece a un `Comité`, tiene N `Miembros` responsables, N `Objetivos`, N `Documentos` y N `Actividades` |
| **Objetivo** | `id`, `programa_id`, `explicacion` | Text | Pertenece a un `Programa`; las `Actividades` también pueden asociarse a N objetivos |
| **Actividad** | `id`, `programa_id`, `responsable_id`, `nombre`, `descripcion`, `prioridad`, `estado`, `inicio_previsto`, `inicio_real`, `fin_previsto`, `fin_real`, `avance`, `lugar`, `presupuesto_previsto`, `presupuesto_real`, `desviaciones`, `problemas` | String, DateTime, Enum, Percentage, Decimal, Text | Pertenece directamente a un `Programa` y a un `Miembro responsable`; contiene N `Tareas`, `Gastos` e `Ingresos`, y se asocia a N `Objetivos` |
| **Tarea de actividad** | `id`, `tarea_maestra_id`, `responsable_id`, `nombre`, `descripcion`, `inicio_previsto`, `inicio_real`, `vencimiento`, `fin_previsto`, `fin_real`, `presupuesto`, `estado`, `avance` | String, DateTime, Decimal, Enum, Percentage | Se referencia desde una `Actividad`; puede tener subtareas, N `Recursos` y N `Hitos`. La FK explícita de Actividad no está detallada en el diseño original |
| **Recurso de actividad** | `id`, `nombre`, `tipo`, `descripcion`, `cantidad_prevista`, `cantidad_real`, `cantidad_actual`, `unidad`, `precio`, `estado` | String, Enum, Decimal | Asignado a una `Tarea de actividad` |
| **Gasto** | `id`, `actividad_id`, `numero_factura`, `fecha`, `descripcion`, `proveedor`, `total`, `estado`, `documento_id` | String, Date, Decimal, Enum | Pertenece a una `Actividad` y puede referenciar un `Documento` |
| **Ingreso de actividad** | `id`, `actividad_id`, `razon`, `fecha`, `monto`, `concepto`, `tipo`, `origen`, `metodo_pago`, `observaciones`, `documentos` | String, DateTime, Decimal, Enum, Text | Pertenece a una `Actividad` |
| **Proveedor** | `id`, `razon_social`, `rif`, `ramo`, `direccion`, `telefono`, `correo`, `nombre_contacto` | String, Email | Referenciado por facturas/gastos; el diseño original no aclara si usan un registro común o guardan el proveedor como texto |

El presupuesto se añade al Programa según la aclaración de negocio posterior al archivo original. Para evitar mezclar planificación y contabilidad, se propone distinguir el `presupuesto_previsto` (línea base inicial), el `presupuesto_vigente` (monto aprobado después de ajustes) y el `presupuesto_ejecutado` (total derivado de movimientos contables registrados). Si `presupuesto_real` pretende representar el monto aprobado ajustado, conviene llamarlo `presupuesto_vigente`; si representa gasto contabilizado, debe derivarse de Finanzas y no actualizarse manualmente. El mecanismo de revisiones presupuestarias debe definirse junto con el dominio financiero.

### Reglas y validaciones

1. Tipos de Programa: `continuo`, `discreto`, `por_evento`. Estados: `programado`, `iniciado`, `pausado`, `cancelado`.
2. `fin_previsto` es nulo para programas `continuos` y obligatorio para programas `discretos` y `por_evento`. `fin_real` registra el cierre efectivo cuando corresponda; una pausa no es un fin.
3. Un Programa puede pausarse y reanudarse manteniendo su identidad. Sus fechas de inicio/fin describen el ciclo de vida del Programa, no ciclos intermedios; si se necesita conservar cada transición de pausa y reanudación, deberá resolverse mediante historial auditable, no mediante un periodo de ejecución implícito.
4. Toda Actividad pertenece directamente a un Programa. Conserva su propio intervalo, estado, avance y presupuesto. El tipo y la obligatoriedad de las fechas de Actividad requieren definición propia; no se heredan automáticamente las reglas de fecha final del Programa.
5. El diseño original exige que Programa, Proyecto y Actividad se vinculen con una función del comité, pero no incluye `funcion_id` en Programa/Actividad. Definir si la relación se obtiene a través del comité o si se añade una referencia explícita.
6. La validación de Programa debe aplicar la regla condicional de la fila 2: `fin_previsto` es nulo para `continuo` y requerido para `discreto` y `por_evento`; la lista original de campos requeridos debe interpretarse con esa condición.
7. El original lista `prioridad` en Actividad, pero su validación requiere `tipo`; confirmar si son el mismo atributo o si falta uno de ellos.
8. El catálogo de métodos de pago de Ingreso está pendiente; las decisiones contables generales se registran en [03](../developer-guides/03-domain-specifications.md).

## 7. Administración y finanzas

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Cuenta** | `id`, `numero_cuenta`, `banco`, `tipo`, `moneda`, `saldo_actual` | String, Enum, Decimal | Registra N `Ingresos`, N `Egresos` |
| **Ingreso** | `id`, `cuenta_id`, `monto`, `fecha`, `documento_soporte_id`, `concepto` | String, Decimal, Date | Acredita a `Cuenta`, requiere `Documento` |
| **Egreso** | `id`, `cuenta_id`, `monto`, `fecha`, `documento_soporte_id`, `concepto` | String, Decimal, Date | Debita de `Cuenta`, requiere `Documento` |
| **Asignación** | `id`, `monto`, `fecha` | String, Decimal, Date | Asocia presupuesto a Proyecto, Periodo de ejecución de un Programa o Evento; la relación tipada con integridad referencial está pendiente de definición en [02](../developer-guides/02-entity-unification.md) y [03](../developer-guides/03-domain-specifications.md) |

### Reglas

1. Todo ingreso y egreso requiere un documento digitalizado como comprobante.
2. Conciliación bancaria, actualización atómica de saldos, sobregiros y formatos están pendientes de definición en [03](../developer-guides/03-domain-specifications.md).

## 8. Contraloría social

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Caso** | `id`, `codigo`, `titulo`, `descripcion`, `fecha_apertura`, `estado`, `denunciante_id` | String, Text, Date, Enum | Posee N `Seguimientos` |
| **Seguimiento** | `id`, `caso_id`, `fecha`, `observacion`, `autor_id` | String, Date, Text | Pertenece a 1 `Caso` |
| **Auditoría** | `id`, `titulo`, `tipo_evaluacion`, `fecha_inicio`, `fecha_fin`, `dictamen` | String, Date, Text | Genera reportes institucionales |
| **Matriz FODA** | `id`, `comite_id`, `tipo_factor`, `descripcion`, `impacto` | String, Enum, Text | Asignada a la supervisión comunitaria |

### Reglas

1. El historial de casos es inmutable. Estados previstos: `abierto`, `en_investigacion`, `cerrado`; se prohíbe la eliminación física.
2. Las auditorías se programan y ejecutan con la periodicidad mínima fijada por el reglamento interno.
3. La integración completa de los cuatro factores FODA, validaciones y flujos de resolución está pendiente de definición en [03](../developer-guides/03-domain-specifications.md).

## 9. Comunicados

### Entidad

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Comunicado** | `id`, `asunto`, `motivo`, `fecha_emision`, `contenido_markdown`, `resolucion_id` | String, Date, Text | Vincula opcionalmente 1 `Resolución` y N `Documentos` |

### Reglas y validaciones pendientes

El alcance, aprobación previa a publicación, segmentación de destinatarios y canales de notificación masiva (email/SMS) deben especificarse en [03](../developer-guides/03-domain-specifications.md).
