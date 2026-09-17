# Definición de Done

Una tarea se considera **terminada (Done)** solo cuando cumple **todas** estas condiciones. Si falta alguna, la issue sigue abierta.

## Checklist completo

### Calidad del código

- [ ] El cambio sigue las convenciones del repo (nombres, lenguaje, estructura).
- [ ] No se agregó código muerto, comentarios innecesarios ni archivos temporales (`tmp_*`, logs).
- [ ] La solución es mínima y no rompe otras áreas.

### Verificación técnica

- [ ] **Typecheck** en verde en el workspace afectado (`tsc -b` en `apps/client`).
- [ ] **Build** en verde (`npm run build --workspace=server` / `--workspace=client`).
- [ ] **Tests** pasan si el área tiene cobertura (`npm test --workspace=server`).
- [ ] Sin errores ni warnings nuevos introducidos.

### Integración

- [ ] Rama de trabajo creada desde la base correspondiente.
- [ ] Commits con **Conventional Commits** y referencia a la issue (`Fixes #N`).
- [ ] **PR** abierto, revisado y aprobado.
- [ ] PR **mergeado** a `main` y rama borrada.

### Entrega

- [ ] **Issue cerrada** automáticamente por el merge.
- [ ] Deploy de Render sobre `main` terminó **con éxito** (ver [Deploy y releases](Deploy-y-releases.md)).
- [ ] Verificación manual del cambio en producción o preview, si aplica.

### Documentación (cuando corresponde)

- [ ] Wiki/`docs` actualizadas si cambió el flujo de trabajo, el deploy o la arquitectura.
- [ ] Migraciones de base de datos versionadas, sin `synchronize` destructivo en producción.

## Definición de "no listo"

- La rama no está actualizada o el PR no tiene base correcta.
- El typecheck/build falla.
- La issue no tiene criterio de aceptación cumplido.
- El cambio toca secretos o cuenta de servicio sin revisión de seguridad.
- El deploy a producción no fue verificado.