# Pull Requests y revisión

Todo cambio que toque `main` (y en general cualquier rama del equipo) entra por **Pull Request**. Esto garantiza revisión, historial claro y que `main` nunca se rompa.

## Flujo completo

1. Crear la rama desde `main` (ver [Flujo de trabajo Git](Flujo-de-trabajo-Git.md)).
2. Implementar y commitear con Conventional Commits.
3. Verificar localmente: typecheck, tests y build.
4. `git push -u origin <rama>`.
5. Abrir el PR apuntando a `main` (o la rama base que corresponda).
6. Pedir revisión, resolver comentarios.
7. **Merge** y borrado de la rama.

## Abrir un PR con `gh`

```bash
gh pr create --base main --title "feat(mobile): ..." --body-file descripcion.txt --assignee <usuario>
```

## Template de descripción del PR

```markdown
## Qué cambia
<Resumen conciso del cambio y por qué.>

## Cómo se verificó
<Typecheck, tests, pruebas manuales realizadas.>

## Archivos modificados
<Lista de rutas principales.>

## Notas para el revisor
<Riesgos, decisiones tomadas, qué mirar con atención.>

Fixes #<número de issue asociada>
```

## Checklist del autor antes de pedir review

- [ ] Typecheck en verde (`tsc -b` en `apps/client`, build en `apps/server`).
- [ ] Tests pasan (si aplica).
- [ ] Solo están los cambios necesarios (diff mínimo).
- [ ] Sin secretos ni archivos temporales en el diff.
- [ ] La rama está actualizada con su base (`git pull --rebase`).
- [ ] El PR referencia la issue (`Fixes #N`).

## Checklist del revisor

- [ ] Entiendo el cambio: si no, lo pregunto en el PR.
- [ ] El cambio resuelve el criterio de aceptación de la issue.
- [ ] Sin regresiones visibles en el área tocada.
- [ ] Nombres, estilo y convenciones del repo respetados.
- [ ] Sin secretos expuestos.
- [ ] Los comentarios se resuelven y se responde a cada uno.

## Reglas de merge

- **[Squash and merge]** en la mayoría de los casos: un PR = un commit limpio en `main`.
- El **autor** pide review; el merge lo hace el **autor** (o la persona de guardia) después de aprobar.
- El PR borra su rama al mergear (`delete-branch`).
- Si Render está configurado para deployar desde `main`, el merge queda validado en producción automáticamente.
- Cerrar la issue **solo via** `Fixes #N` en el PR (no manualmente).

## Convenciones de nombre de rama

- `feature/<slug>` para funcionalidades.
- `fix/<slug>` para correcciones.
- `docs/<slug>` para documentación.
- Ejemplo: `fix/main-buttons-issue-1` → PR que cierra la issue #1.