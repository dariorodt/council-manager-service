# 05 · Estrategia de almacenamiento documental

> Estado: consultar [00-work_tracker.md](00-work_tracker.md); el tracker es la fuente autoritativa.

## Sumisión

- **Tipo:** diseño / arquitectura
- **Problema:** el diseño contempla Base64 y almacenamiento de objetos, pero no decide la ubicación del binario ni su ciclo de vida.
- **Resultado esperado:** persistencia eficiente, privada y portable, con integridad verificable y metadatos consultables.
- **Dependencias:** 04 para aislamiento de archivos por consejo; 06 para eventos sobre documentos.

## Brecha original

Evaluar el impacto de rendimiento al almacenar binarios Base64 en la base de datos frente a la integración de un Object Storage (S3/MinIO), manteniendo en BD la URL, el hash de integridad y la transcripción Markdown.

## Contexto actual

El diseño propone guardar URL, transcripción y tamaño; el modelo actual [Document](../../app/Models/Document.php) tiene `url` y `transcription`, entre otros campos, pero no define un backend privado de objetos.

## Propuesta inicial — por validar

Guardar binarios en Object Storage privado compatible con S3/MinIO, accedido mediante la abstracción Filesystem de Laravel. Persistir en base de datos la clave interna del objeto (no una URL pública), disco, nombre original, MIME detectado, tamaño, SHA-256, versión, autor y estado. Mantener la transcripción Markdown como texto separado, sanitizado al renderizar. No usar Base64 como almacenamiento persistente.

Autorizar cada descarga desde la aplicación y emitir enlaces firmados de vida corta cuando se necesiten. Validar contenido MIME y tamaño real, limitar tipos permitidos y definir retención, versionado y eliminación lógica. Evaluar análisis antimalware según el riesgo y el proveedor seleccionado.

## Alcance y criterios de aceptación

- Decidir backend, privacidad, cifrado, límites de tamaño y tipos soportados.
- Definir metadatos, hashing, versionado y estados del documento.
- Definir autorización de carga, lectura, descarga, reemplazo y retención.
- Definir procesamiento de transcripciones y sanitización.
- Especificar fallos/reintentos cuando el objeto se almacena pero la transacción de base de datos falla, y viceversa.
- Definir migración de archivos actuales y verificación de integridad.

## Preguntas abiertas

- ¿Qué proveedor o infraestructura operativa se soportará primero: S3, MinIO u otro?
- ¿Cuáles son los límites de tamaño y retención por tipo documental?
- ¿Se requiere versionado legal o solo reemplazo con historial?
