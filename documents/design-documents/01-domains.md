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
2. Proyectos, programas y actividades de un comité se vinculan explícitamente a sus funciones registradas.
3. `Comité`: `nombre`, `responsable_id`, `estado` y `acta_aprobacion_id` son requeridos. Estados: `creado`, `en_funciones`, `suspendido`.
4. `Función`: `nombre` y `comite_id` son requeridos.

## 5. Proyectos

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
| **Proyecto** | `id`, `comite_id`, `funcion_id`, `nombre`, `descripcion`, `fecha_inicio`, `fecha_fin`, `porcentaje_avance`, `estado` | String, Date, Float, Enum | Pertenece a `Comité`, contiene N `Tareas`, N `Hitos` |
| **Tarea** | `id`, `proyecto_id`, `tarea_maestra_id`, `titulo`, `responsable_id`, `fecha_inicio`, `fecha_vencimiento`, `estado` | String, Date, Enum | Pertenece a `Proyecto`, auto-relación para subtareas, usa N `Recursos` |
| **Hito** | `id`, `proyecto_id`, `nombre`, `fecha_entrega`, `completado` | String, Date, Boolean | Pertenece a `Proyecto` |
| **Recurso** | `id`, `tarea_id`, `tipo`, `descripcion`, `costo_estimado`, `costo_real` | String, Enum, Decimal | Asignado a `Tarea` |
| **Factura** | `id`, `proveedor_id`, `proyecto_id`, `numero_factura`, `monto_total`, `fecha_emision` | String, Decimal, Date | Vincula `Proveedor` y `Proyecto`/`Recurso` |

### Reglas

1. La fecha de un hito debe estar dentro del rango de inicio y vencimiento de la tarea o proyecto asociado.
2. El responsable de una tarea debe pertenecer al comité titular del proyecto.
3. El proyecto debe vincularse formalmente a una función validada del comité.
4. Cálculo de avance:
   - `programado`: 0%.
   - `en_ejecución`, `pausada` o `anulada`: porcentaje dinámico (1%-99%) según tareas e hitos completados.
   - `completado`: 100%.

### Validaciones

- Aplican los campos requeridos definidos para cada entidad.
- RIF: `^[VEJPG]-\d{8}-\d$`.

## 6. Programas y actividades

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Programa** | `id`, `nombre`, `tipo`, `inicio`, `fin_previsto`, `estado` | String, Enum, Date | Posee N `Objetivos`, N `Actividades` |
| **Objetivo** | `id`, `programa_id`, `descripcion`, `meta_cuantitativa` | String, Text, Float | Pertenece a 1 `Programa` |
| **Actividad** | `id`, `programa_id`, `funcion_id`, `nombre`, `presupuesto_previsto`, `presupuesto_real`, `desviacion`, `problemas` | String, Decimal, Text | Pertenece a 1 `Programa`, contiene N `Tareas`, N `Gastos` |
| **Ingreso (Actividad)** | `id`, `actividad_id`, `monto`, `fecha`, `metodo_pago` | String, Decimal, Date, Enum | Asociado a 1 `Actividad` |
| **Proveedor** | `id`, `rif`, `razon_social`, `telefono`, `direccion` | String | Vinculado a N `Facturas`/`Gastos` |

### Reglas y validaciones

1. `fin_previsto` es obligatorio únicamente para programas de tipo `discreto`; en programas `continuos` permanece nulo.
2. Toda actividad debe adscribirse a un programa matriz y vincularse a una función de comité.
3. Aplican los campos requeridos de `Programa`, `Objetivo` y `Actividad`.
4. La enumeración de campos y métodos de pago para `Ingreso` está pendiente; ejemplos propuestos son transferencia, pago móvil y efectivo. Las decisiones generales de finanzas se registran en [03](../developer-guides/03-domain-specifications.md).

## 7. Administración y finanzas

### Entidades

| Entidad | Atributos principales | Tipos | Relaciones |
| :---- | :---- | :---- | :---- |
| **Cuenta** | `id`, `numero_cuenta`, `banco`, `tipo`, `moneda`, `saldo_actual` | String, Enum, Decimal | Registra N `Ingresos`, N `Egresos` |
| **Ingreso** | `id`, `cuenta_id`, `monto`, `fecha`, `documento_soporte_id`, `concepto` | String, Decimal, Date | Acredita a `Cuenta`, requiere `Documento` |
| **Egreso** | `id`, `cuenta_id`, `monto`, `fecha`, `documento_soporte_id`, `concepto` | String, Decimal, Date | Debita de `Cuenta`, requiere `Documento` |
| **Asignación** | `id`, `monto`, `destino_tipo`, `destino_id`, `fecha` | String, Enum, Decimal | Vincula movimiento a Proyecto/Programa/Evento |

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
