# Seguridad y entornos

La seguridad de credenciales y datos es responsabilidad de todo el equipo. La regla de oro: **nunca un secreto viaja por el repositorio.**

## Reglas absolutas

1. **No commitear secretos**: contraseñas, tokens, `RENDER_API_KEY`, JWT, claves API, `database.sqlite`.
2. **No subir `.env` reales** al repo. Solo existe el template `.env.example` con valores vacíos o placeholders.
3. **No pegar valores de secretos en chats, issues ni PRs** (ni siquiera ocultos).
4. Si se expone un secreto (incluso en un commit viejo), se **rota inmediatamente**: el historial de git puede revivirlo.

## Variables de entorno

### Local (desarrollo)

- Copiar `.env.example` → `.env` y completar con valores locales.
- `.env` está en `.gitignore` y **nunca** se pushea.

### Producción (Render)

- Las credenciales se generan/proveen en el dashboard o via `fromDatabase`.
- En `render.yaml`:
  - `fromDatabase` / `fromService` → referencias seguras, no valores literales.
  - `generateValue: true` → Render genera el secreto (ej. `JWT_SECRET`).
  - `sync: false` → el valor se carga manualmente en el dashboard y nunca se sincroniza desde el repo.

## Manejo de `RENDER_API_KEY`

- Se usa **exclusivamente** desde el entorno de la persona (`$env:RENDER_API_KEY`).
- Nunca se escribe, muestra ni commitea su valor.
- Operaciones que mutan Render (cambiar rama, crear/desplegar/suspender servicios) requieren **confirmación previa** del equipo.

## Checklist de revisión de seguridad en PRs

- [ ] El diff no contiene valores de secretos, IDs de cuenta o URLs internas.
- [ ] No se agregaron archivos globales (`*.env`, `*.pem`, `*.key`, `database.sqlite`) al historial.
- [ ] Las credenciales nuevas se cargaron como variables secretas, no hardcodeadas.
- [ ] Los logs no imprimen datos sensibles (contraseñas, tokens, datos personales).
- [ ] Endpoints nuevos validan autenticación/autorización (JWT B2B, roles).

## Manejo de datos

- No subir a git muestras de bases de datos ni dumps con datos personales reales.
- Los seeds de demo usan datos ficticios.
- Cambios destructivos de esquema: respaldo previo y confirmación del equipo (ver [Deploy y releases](Deploy-y-releases.md)).