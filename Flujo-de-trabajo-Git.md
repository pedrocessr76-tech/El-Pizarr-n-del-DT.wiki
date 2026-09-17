# Flujo de trabajo Git

Este es el modelo de ramas del equipo. Sirve para que el historial se mantenga legible y `main` siempre quede en estado desplegable.

## Modelo de ramas

| Rama | Uso | Regla |
|---|---|---|
| `main` | **Producción**. Render hace deploy automático desde acá. | Nunca pushear directo. Solo se actualiza con merges de PRs revisados. |
| `dev` | Integración. Estado más avanzado que `main`, donde conviven features. | Nunca pushear directo. Actualizar con PRs. |
| `feature/<nombre>` | Ramas de trabajo para una issue. | Se crean desde `main` (o `dev` según el caso) y se integran por Pull Request. |
| `fix/<nombre>` | Correcciones de bugs. | Igual que feature, con PR que cierra la issue (`Fixes #N`). |

## Crear una rama de trabajo

Siempre partir de la rama actualizada:

```bash
git checkout main
git pull
git checkout -b feature/armado-de-equipo-nuevo
```

## Mensajes de commit: Conventional Commits

Seguimos **Conventional Commits** para que el historial sea claro y se pueda generar changelog:

```
<type>(<scope>): <descripción corta en imperativo>

<body opcional: qué y por qué>
```

- `feat`: nueva funcionalidad
- `fix`: corrección de bug
- `refactor`: cambios sin cambio de comportamiento
- `style`: formato, espacios, CSS
- `docs`: documentación
- `test`: tests
- `chore`: build, deps, config
- `perf`: mejoras de rendimiento

Ejemplos:

```bash
git commit -m "feat(b2b): agregar bloqueo de horarios"
git commit -m "fix(mobile): botones con ancho casi completo

Quita el tope max-w-lg del contenedor mobile.

Fixes #1"
```

### Reglas de commits

- Un commit = un cambio lógico.
- Mensaje en español, imperativo, claro.
- Si la rama resuelve una issue, referenciarla con `Fixes #N` en el cuerpo (o en el PR).
- **Nunca** committear secretos, builds, ni archivos temporales (`node_modules`, `dist`, `.env`, `tmp_*`).

## Push y actualización

```bash
git push -u origin feature/mi-rama
git pull --rebase   # antes de pushear si tu rama quedó atrás
```

- Preferir `rebase`/`fast-forward` en integraciones locales para mantener historial lineal.
- **Nunca** `git push --force` hacia `main` o `dev`.

## Antes de abrir un PR

1. Typecheck y tests en verde (ver [Definición de Done](Definicion-de-Done.md)).
2. Revisar el diff: que solo contenga lo necesario.
3. Actualizar la rama con el origen (`git pull --rebase origin main` si la base avanzó).
4. Abrir el PR (ver [Pull Requests y revisión](Pull-Requests-y-revision.md)).