# Sistema de Gestión de Consejos Comunales

Aplicación web para apoyar la gestión de miembros, asambleas, documentos, comités y la planificación de proyectos y programas de los consejos comunales. El proyecto está construido con Laravel; ofrece páginas renderizadas con Blade y una API HTTP pequeña para autenticación y operaciones de usuario.

## Estado del proyecto

La documentación del producto está organizada bajo [`documents/`](documents/). El [overview](documents/design-documents/00-project_overview.md) y el [modelo de dominios](documents/design-documents/01-domains.md) expresan el diseño en evolución, no una descripción completa de funcionalidad ya implementada. Por ejemplo, proponen módulos financieros y de contraloría social que todavía no aparecen como flujos completos en la aplicación.

Actualmente el repositorio incluye:

- Vistas web protegidas por autenticación para miembros, documentos, asambleas, comités, proyectos, programas y otros recursos operativos.
- Rutas API para registro e inicio de sesión, y rutas protegidas con Sanctum para consultar el usuario y el perfil, cerrar sesión y renovar el token.
- Modelos Eloquent, migraciones y algunos seeders para las entidades principales.
- Activos de frontend compilados con Vite, Tailwind CSS y el plugin de Laravel.

Consulta las rutas en `routes/web.php` y `routes/api.php` para conocer la interfaz disponible. No des por implementados los requisitos que solo aparecen en el documento de diseño.

## Requisitos

- PHP según la restricción del proyecto (`^8.2`) y Composer.
- Node.js y npm.
- PostgreSQL por defecto en `.env.example`; también hay configuración alternativa para MySQL/MariaDB.

## Preparar el entorno local

Desde PowerShell, en la raíz del repositorio:

```powershell
composer install
npm install
Copy-Item .env.example .env
php artisan key:generate
```

Antes de migrar, configura en `.env` la conexión de base de datos. El ejemplo usa PostgreSQL (`council_manager_service`); crea esa base de datos y ajusta usuario y contraseña según tu entorno.

```powershell
php artisan migrate --seed
```

Para iniciar el servidor Laravel, el listener de colas y Vite en paralelo:

```powershell
composer run dev
```

La aplicación web queda disponible normalmente en `http://localhost:8000`. Para compilar los activos para producción:

```powershell
npm run build
```

## Pruebas

```powershell
composer test
```

El entorno de pruebas de PHPUnit está configurado para usar SQLite en memoria. Las pruebas del repositorio se ejecutan con Pest.

## Estructura principal

- `app/Models/`: modelos Eloquent del dominio.
- `app/Http/Controllers/`: controladores web y API.
- `app/Policies/`: políticas de autorización.
- `database/migrations/`, `database/factories/`, `database/seeders/`: esquema y datos iniciales/de prueba.
- `routes/`: rutas web y API.
- `resources/views/`, `resources/js/`, `resources/css/`: interfaz Blade y activos frontend.
- `tests/Feature/`, `tests/Unit/`: pruebas Pest.
- `documents/design-documents/`: visión del proyecto y decisiones/diseño de dominios.
- `documents/developer-guides/`: workflow de implementación, tracker autoritativo y un documento por proceso activo.

## Desarrollo

Sigue las indicaciones de [`AGENTS.md`](AGENTS.md) y el [workflow de procesos](documents/developer-guides/01-process.md). Todo trabajo en vuelo debe estar registrado en el [work tracker](documents/developer-guides/00-work_tracker.md) y tener un documento de proceso asociado.
