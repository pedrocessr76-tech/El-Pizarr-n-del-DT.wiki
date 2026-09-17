# Gestión de issues

Las issues son la unidad de trabajo del equipo. Toda tarea, bug o mejora se documenta primero como issue.

## Etiquetas (labels) del proyecto

| Label | Uso |
|---|---|
| `bug` | Algo que no funciona. |
| `enhancement` | Nueva funcionalidad o mejora. |
| `documentation` | Cambios en docs o wiki. |
| `question` | Dudas que requieren aclaración. |
| `good first issue` | Tareas aptas para empezar. |
| `help wanted` | Tareas que buscan colaboración. |

## Cómo crear una issue correcta

### Template recomendado

```markdown
## Descripción
<Qué se necesita o qué está fallando.>

## Cómo reproducir (para bugs)
1. Pasos
2. Para
3. Reproducir

## Comportamiento esperado
<Qué debería pasar.>

## Comportamiento actual
<Qué pasa hoy.>

## Archivos / áreas relacionadas
<Rutas o componentes implicados.>

## Criterio de aceptación
- [ ] Condición 1
- [ ] Condición 2
```

### Reglas al crearla

- **Título** claro y con prefijo de área cuando ayude: ej. `[Mobile]`, `[B2B]`, `[API]`.
- **Asignar** a la persona responsable (o dejar sin asignar si es trabajo en cola).
- **Etiquetar** con al menos un label.
- Los **bugs** siempre llevan pasos de reproducción y comportamiento esperado vs actual.
- Las **mejoras** llevan criterio de aceptación para saber cuándo está resuelta.

## Ciclo de vida de una issue

1. **Abierta (OPEN)**: documentada y lista para tomar.
2. **Asignada**: alguien se hace responsable.
3. **En curso**: el asignado trabaja en una rama `feature/*` o `fix/*` desde la issue.
4. **Cerrada (CLOSED)**: se cierra automáticamente cuando el PR que la resuelve referencia `Fixes #N` y se mergea.

## Buenas prácticas del equipo

- Una issue por tarea. Si el trabajo es grande, partirlo en varias issues.
- El **criterio de aceptación** es la base del checklist de revisión del PR.
- Usar **milestones** para agrupar issues de una misma entrega si el trabajo es en fases.
- Comentar avances o bloqueos en la issue, no fuera de ella.
- No cerrar una issue manualmente si todavía hay un PR en curso: se cierra sola al mergear.