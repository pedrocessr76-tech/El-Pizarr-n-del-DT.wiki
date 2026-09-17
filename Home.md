# El Pizarrón del DT — Wiki del equipo

Bienvenidos a la wiki de **El Pizarrón del DT**. Este espacio define **cómo trabajamos en equipo**: cómo estructuramos el repositorio, creamos issues, abrimos PRs, desplegamos en Render y manejamos la seguridad del proyecto.

## ¿Qué es el proyecto?

- **El Pizarrón del DT**: juego de gestión de fútbol — armado de equipo, formación, historial de partidos, catálogo de cartas y torneo Élite.
- **Sistema de Canchas (B2B)**: plataforma SaaS de reservas y gestión de turnos de canchas, con roles admin / cliente.
- **PWA**: instalable, con notificaciones en tiempo real vía WebSocket.

## Stack

- **Monorepo npm** con workspaces: `apps/server` (API NestJS/TypeORM/PostgreSQL) y `apps/client` (React/Vite/Tailwind).
- Base de datos PostgreSQL alojada en **Render** (`el-pizarron-db`).
- Deploy de producción: **Render** (desde la rama `main`).

## Guía rápida del flujo de trabajo

| Tema | Página |
|---|---|
| Cómo está armado y cómo funciona el sistema | [Arquitectura y funcionamiento](Arquitectura-y-funcionamiento.md) |
| Ramas, commits y reglas de git | [Flujo de trabajo Git](Flujo-de-trabajo-Git.md) |
| Crear y gestionar issues | [Gestión de issues](Gestion-de-issues.md) |
| Abrir PRs y revisar código | [Pull Requests y revisión](Pull-Requests-y-revision.md) |
| Cuándo una tarea está terminada | [Definición de Done](Definicion-de-Done.md) |
| Deploy y releases en Render | [Deploy y releases](Deploy-y-releases.md) |
| Manejo de credenciales y secretos | [Seguridad y entornos](Seguridad-y-entornos.md) |

## Regla de oro

> **`main` es producción.** Todo lo que se mergea a `main` se despliega automáticamente en Render. Por eso nunca se pushea directo a `main`: siempre pasa por una rama y un Pull Request revisado.