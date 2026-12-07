# 03 · Especificación de dominios

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño
- **Problema:** faltan reglas, esquemas y validaciones en Finanzas, Contraloría Social (incluida la matriz FODA integral) y Comunicados.
- **Resultado esperado:** especificaciones suficientes para aprobar los flujos y posteriormente implementarlos con reglas verificables.
- **Dependencias:** 02 para vincular asignaciones a iniciativas; 05 para adjuntar comprobantes; 06 para historial auditable.

## Brecha original

Completar especificaciones de reglas de negocio, esquemas de datos y validaciones para Finanzas, Contraloría Social (matriz FODA integral) y Comunicados.

## Contexto actual

El documento de dominios enumera cuentas, ingresos, egresos y asignaciones; casos, seguimientos, auditorías y factores FODA; y comunicados con documentos opcionales. No detalla conciliación, ciclo de aprobación ni segmentación de audiencia.

## Propuesta inicial — por validar

### Finanzas

Definir un libro de movimientos como fuente de verdad: cuenta, dirección (ingreso/egreso), importe positivo, moneda, fecha, concepto, comprobante y estado. El registro de un movimiento actualizaría el saldo de forma atómica. Los movimientos registrados serían inmutables; las correcciones se harían mediante reverso y nueva transacción. Transferencias entre cuentas producirían ambos asientos dentro de una operación atómica. Las asignaciones presupuestarias vincularían montos a iniciativas y categorías.

### Contraloría social

Separar el expediente del caso de su historial de seguimiento. Definir estados y transiciones explícitas; registrar comentarios, evidencias, autor y fecha como eventos no destructivos. Completar FODA con fortalezas, oportunidades, debilidades y amenazas, además de impacto, evidencia y acciones con responsable y fecha objetivo. Precisar privacidad del denunciante, permisos y reglas para reapertura y cierre.

### Comunicados

Definir flujo `borrador → revisión → aprobado → publicado → archivado`, autor, aprobador, audiencia, fechas y adjuntos. La publicación externa requeriría aprobación. Si se usan email/SMS, registrar canal y resultado de entrega, y definir reintentos, bajas y manejo de datos de contacto.

## Alcance y criterios de aceptación

- Especificar entidades, campos, relaciones, estados y transiciones para los tres dominios.
- Definir importes, moneda, precisión, métodos de pago y conciliación para finanzas.
- Definir permisos, historial, evidencias, privacidad y retención para casos y auditorías.
- Completar los cuatro factores FODA y el ciclo de acciones correctivas.
- Definir audiencia, aprobación, canales, reintentos y visibilidad de comunicados.
- Establecer invariantes y criterios de aceptación verificables antes de implementación.

## Preguntas abiertas

- ¿Se permiten saldos negativos y quién puede autorizar excepciones?
- ¿Qué reglamento fija la periodicidad de auditorías y los plazos de retención?
- ¿Qué comunicados requieren publicación pública frente a distribución interna?
- ¿Qué canales y proveedores de notificación entran en el alcance inicial?
