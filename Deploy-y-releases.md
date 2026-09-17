# Deploy y releases

El proyecto se despliega en **Render**. Dos servicios apuntan a la rama **`main`** con `autoDeploy: yes`:

| Servicio | Tipo | URL | Rama |
|---|---|---|---|
| `el-pizarron-api` | Web service (Node/NestJS) | https://el-pizarron-api.onrender.com | `main` |
| `el-pizarron-web` | Static site (React/Vite) | https://el-pizarron-web.onrender.com | `main` |
| `el-pizarron-db` | PostgreSQL | — | — |

## Cómo se dispara un deploy

- **Automático**: cada push/merge a `main` con auto-deploy activo dispara build + deploy.
- **Manual**: desde el dashboard de Render, botón **Manual Deploy → Deploy latest commit** (o *Clear build cache & deploy*).

## Fuente de verdad

- El **blueprint** está en `render.yaml` en la raíz del repo (servicios, build/start commands, variables `fromDatabase`).
- La **rama** se configura por servicio en el dashboard (`Settings → Git Repository → Branch`): el `render.yaml` no declara la rama.
- Reglas a respetar en `render.yaml`:
  - **Nunca** escribir valores secretos literales (contraseñas, JWT).
  - Usar `fromDatabase`/`fromService` para credenciales y URLs.
  - Usar `generateValue: true` o `sync: false` para secretos que se cargan manualmente.

## Base de datos y migraciones

- PostgreSQL en el mismo plan/región que la API (`virginia`, free).
- `DB_SYNCHRONIZE=false` en producción: los cambios de esquema van por **migraciones versionadas** en `apps/server/src/migrations`.
- `DB_MIGRATIONS=true` para que las migraciones corran en el start.
- Nunca romper la base con cambios destructivos sin respaldo y confirmación del equipo.

## Validación post-deploy (checklist)

1. API: `GET /health/b2b` responde OK (healthCheckPath del servicio).
2. Web: carga la app y el build de producción no arroja errores de consola.
3. CORS: la app usa `el-pizarron-api.onrender.com` (inyectado por `VITE_API_URL`).
4. Logs de Render sin errores de build/start.
5. Probar el flujo principal de la entrega en el entorno desplegado.

## Releases

- Se recomienda **taggear releases** con semver (`v1.0.0`, `v1.1.0`) apuntando a commits de `main` que ya se desplegaron.
- GitHub Releases opcional para changelog público; el historial de Conventional Commits facilita generarlo.