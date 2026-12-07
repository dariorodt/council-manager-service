# Visión general del proyecto

Este documento contiene el propósito, alcance y visión arquitectónica de Community Leadership Platform. Junto con [01-domains.md](01-domains.md), reemplaza la parte correspondiente del documento de diseño original. Las brechas pendientes se gestionan en el [work tracker](../developer-guides/00-work_tracker.md), que es la fuente autoritativa de estado.

> **Estado:** diseño en evolución. Las propuestas y requisitos de este documento expresan el diseño deseado; no prueban que esas capacidades estén implementadas ni que todas las decisiones estén aprobadas.

## 1. Introducción y propósito

### 1.1 Objetivo del sistema

La plataforma busca digitalizar, estandarizar y transparentar la gestión operativa, administrativa, financiera y de contraloría social de las organizaciones comunitarias y Consejos Comunales, bajo un enfoque de gobierno participativo.

El sistema proporcionará mecanismos para el seguimiento de la participación ciudadana, la trazabilidad de los fondos públicos y comunitarios, la gestión descentralizada de proyectos y comités de trabajo, y la inmutabilidad de los registros de decisiones (asambleas y resoluciones).

### 1.2 Alcance inicial

El alcance previsto para el MVP 1.0 es la gestión del censo e historial de miembros, control de acceso basado en roles (RBAC), gestión de convocatorias, actas y acuerdos en asambleas, control operativo de comités, formulación y seguimiento de proyectos y programas, administración básica de cuentas y movimientos financieros, y registro inmutable de casos de contraloría social.

El documento de diseño original es un borrador en evolución. Los vacíos de multi-tenancy, almacenamiento, auditoría, eventos y dominios incompletos tienen procesos individuales en el [work tracker](../developer-guides/00-work_tracker.md).

## 2. Arquitectura general

La arquitectura objetivo separa presentación, aplicación e infraestructura para desacoplar la interfaz, las reglas de negocio y la persistencia.

```text
+--------------------------------------------------------------------------+
|                         CAPA DE PRESENTACIÓN                             |
+--------------------------------------------------------------------------+
                                    | HTTP/JSON (REST API)
                                    v
+--------------------------------------------------------------------------+
|                          CAPA DE APLICACIÓN                              |
|  [ Servicios de Dominio ] [ Flujos de Negocio ] [ Reglas & Validaciones ]|
+--------------------------------------------------------------------------+
                                    | ORM / Adaptadores
                                    v
+--------------------------------------------------------------------------+
|                      CAPA DE INFRAESTRUCTURA                             |
|  [ BD Relacional ]  [ Storage de Archivos ]  [ Servicios Notificación ]  |
+--------------------------------------------------------------------------+
```

### 2.1 Capa de presentación

El diseño inicial contempla una aplicación web responsiva y accesible, con estos módulos:

- **Autenticación e inicio:** control de acceso, inicio de sesión y panel principal.
- **Gestión documental:** repositorio central de expedientes, acuerdos y digitalización.
- **Asambleas y reuniones:** métricas de asistencia, convocatorias, quorum y acuerdos.
- **Unidad ejecutiva:** comités de trabajo, proyectos de infraestructura y programas sociales.
- **Unidad administrativa y financiera:** libros contables, cuentas, presupuesto y facturación.
- **Contraloría social:** supervisión comunitaria, fiscalización, auditorías y matriz FODA.
- **Configuración:** usuarios, roles, permisos y parámetros del consejo.

La propuesta original describe una SPA. La aplicación existente usa vistas Laravel Blade; no se debe asumir que la SPA ni todos los módulos descritos ya están implementados. El stack y la evolución de la interfaz deberán quedar documentados como decisiones cuando se aprueben.

### 2.2 Capa de aplicación

La lógica de aplicación se organiza alrededor de casos de uso y reglas de dominio:

- Gestión de miembros y roles.
- Convocatorias y actas de asambleas, con reglas de cierre y trazabilidad.
- Ciclo de vida de comités, aprobación, delegación y funciones.
- Ejecución de proyectos y programas, tareas jerárquicas, hitos, recursos y cálculo de avance.
- Finanzas y conciliación, con movimientos respaldados por comprobantes.
- Comunicados e información institucional.
- Gestión de eventos, calendarios y reservas, cuyo alcance se especifica en [07](../developer-guides/07-community-events.md).

### 2.3 Capa de infraestructura y persistencia

- **Base de datos:** motor relacional con integridad referencial, transacciones ACID y soporte para datos estructurados y JSON.
- **Archivos:** el diseño original propone una estrategia híbrida con Base64 para transferencia/vista previa y almacenamiento físico de adjuntos; la persistencia definitiva y sus metadatos están pendientes de resolución en [05](../developer-guides/05-document-storage.md).
- **Aislamiento de consejos:** estrategia SaaS multi-tenant pendiente de resolución en [04](../developer-guides/04-multi-tenancy.md).
- **Auditoría:** esquema de trazabilidad pendiente de resolución en [06](../developer-guides/06-audit-trail.md).
- **Caché y colas:** queda por definir la estrategia de caché en memoria y procesamiento asíncrono.
- **Servicios externos:** capa de integración prevista para correo transaccional, SMS y notificaciones in-app.

El repositorio actual usa Laravel, Sanctum, vistas Blade y Vite con Tailwind CSS; `.env.example` configura PostgreSQL por defecto y contiene opciones para MySQL/MariaDB. Esta descripción refleja el estado del repositorio, no una decisión de arquitectura SaaS aprobada.

## 3. Navegación e interfaz

La propuesta utiliza navegación lateral contextual y un área central de contenido:

```text
+-----------------------------------------------------------------------+
|  LOGO PLATAFORMA    |  Barra de Estado / Usuario / Notificaciones     |
+-----------------------------------------------------------------------+
|  [Módulo]           |                                                 |
|  - Inicio           |  ÁREA DE TRABAJO PRINCIPAL                      |
|  - Asambleas        |                                                 |
|  - Ejecutiva        |  (Dashboards, Formularios, Tablas de Datos)     |
|  - Finanzas         |                                                 |
|  - Contraloría      |                                                 |
|  - Configuración    |                                                 |
+-----------------------------------------------------------------------+
```

### 3.1 Módulos de interfaz propuestos

1. **Autenticación e inicio:** acceso por credenciales y panel de bienvenida con accesos según el rol.
2. **Asambleas y reuniones:** indicadores de asistencia media y variación respecto a la asamblea anterior; histórico de convocatorias y quorum; próximas convocatorias; resoluciones; búsqueda de actas y registro de asambleas.
3. **Módulos por unidad organizativa:**
   - **Unidad Ejecutiva:** vistas Kanban/Gantt para proyectos y programas.
   - **Administración y Finanzas:** balances, comprobantes y estado presupuestario.
   - **Contraloría Social:** casos, auditorías y matriz FODA.
4. **Configuración:** administración de miembros, usuarios, roles y permisos; distribución de miembros por unidad; parametrización del correlativo de asambleas.
