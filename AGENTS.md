# Guía para agentes y contribuidores

## Documentación del proyecto

- La visión y el diseño de dominios viven en [`documents/design-documents/`](documents/design-documents/). Trátalos como diseño en evolución: comprueba el comportamiento real en el código y no presentes requisitos propuestos como funcionalidades implementadas.
- [`documents/developer-guides/00-work_tracker.md`](documents/developer-guides/00-work_tracker.md) es la fuente autoritativa del estado, prioridad y siguiente acción de cada proceso en vuelo.
- Sigue [`documents/developer-guides/01-process.md`](documents/developer-guides/01-process.md) desde la sumisión hasta el shipping. Todo proceso activo debe tener una fila en el tracker y un documento individual `nn-specific_topic.md` basado en la plantilla del workflow.
- Mantén el estado solo en el tracker; no dupliques estados divergentes en documentos individuales. Registra bloqueos, decisiones y siguientes pasos explícitamente.
- Antes de implementar un proceso, comprueba que su alcance y diseño estén aprobados en el tracker. Si una urgencia requiere una excepción, documenta el motivo y la revisión posterior.

## Cambios de código

- Antes de cambiar código, revisa rutas, controladores, modelos, políticas, migraciones y pruebas relacionados. Mantén los cambios acotados y sigue los patrones existentes de Laravel.
- Para cambios de esquema, crea una migración nueva; no edites migraciones que ya puedan haberse ejecutado. Mantén modelos, validación, autorización y controladores coherentes.
- Añade o actualiza pruebas Pest para el comportamiento modificado. Ejecuta `composer test` y, si tocas JavaScript, CSS o vistas con activos compilados, ejecuta también `npm run build`.
- No incluyas secretos ni valores locales de `.env` en el repositorio. Usa `.env.example` para documentar configuración compartida no sensible.
- Mantén actualizados README, tracker, documento del proceso y documentos de diseño directamente afectados; actualiza el estado del tracker al avanzar y al completar shipping.

## Idioma y convenciones de código

- Escribe en inglés los identificadores del código: nombres de archivos fuente, clases, interfaces, traits, métodos, funciones, variables, propiedades, constantes, claves de configuración, rutas, tablas, columnas, valores internos de enums, pruebas, factories y seeders. Sigue las convenciones de nombres propias del lenguaje y del patrón existente.
- Escribe en inglés los comentarios, docblocks, mensajes técnicos de logs y excepciones. Prefiere código claro y autoexplicativo; comenta solo las decisiones no obvias.
- Mantén en español la documentación del proyecto, incluidos README, documentos de diseño, guías de desarrollo y este archivo, hasta que se acuerde cambiar el idioma documental.
- El texto visible para usuarios debe gestionarse mediante los recursos de localización del producto; las traducciones pueden estar en español. No incrustes texto localizado en la lógica de controladores o modelos. Las etiquetas internas, claves y nombres de las traducciones siguen en inglés.
- Trata los identificadores y nombres persistidos en español que ya existan como legado: no los renombres incidentalmente. Cualquier cambio de esquema, contrato API o dato persistido requiere una tarea explícita con migración y compatibilidad revisadas.
