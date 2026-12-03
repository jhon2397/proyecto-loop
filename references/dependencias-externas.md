# Dependencias externas del loop

> El loop invoca skills que no son suyas. En la máquina local suelen estar; en una
> sesión cloud, muchas no, porque los plugins y las skills del usuario no viajan. Este
> archivo dice qué verifica cada una, para que una etapa que no la encuentra sepa
> exactamente qué dejó sin revisar.

## La regla

Antes de invocar una skill de esta tabla, comprobá que esté disponible. Si no está:

1. **No la saltees en silencio** ni des por aprobada la revisión que hacía.
2. Registrá en `.loop/review-log.md` una línea con este formato exacto:

   `NO VERIFICADO — <skill> no disponible en este entorno. Quedó sin evaluar: <qué>.`

   donde `<qué>` es lo concreto de esta tarea: la pantalla, la regla o el cambio que esa
   skill habría revisado. "La UI" no alcanza; "la jerarquía visual (UI-007) de
   H-03 · Checkout" sí.
3. Seguí con la etapa. Estas líneas **no bloquean** la entrega, pero `project-loop` las
   lista en el reporte de entrega.

### Disponible pero no invocada

La misma regla vale si la skill estaba y la etapa no la llamó. Una skill **corrió** solo
si hubo una llamada a la herramienta Skill con su nombre; leer el diff y opinar es una
revisión propia del agente, no la skill. En ese caso la línea es:

   `NO VERIFICADO — <skill> no se invocó. Quedó sin evaluar: <qué>.`

y lo que el agente haya encontrado por su cuenta se registra con fuente `revisión propia`.
No existe el modo "inline": si no hubo llamada, no hubo skill.

Las marcadas como vendoreadas viajan dentro del proyecto (ver `.claude/loop/TERCEROS.md`):
están disponibles también en la nube.

## Qué verifica cada una

| Skill | La usan | Qué verifica | Vendoreada |
|---|---|---|---|
| `engineering:code-review` | loop-review | correctitud, seguridad y rendimiento del diff | no — la provee la app |
| `engineering:debug` | fix-loop | diagnóstico de fallos no obvios | no — la provee la app |
| `engineering:architecture` | plan-architect | decisiones de arquitectura y ADRs | no — la provee la app |
| `engineering:system-design` | plan-architect | diseño del sistema | no — la provee la app |
| `engineering:deploy-checklist` | loop-ship, code-exec, project-loop | checklist previo a desplegar | no — la provee la app |
| `design:design-critique` | plan-architect, loop-review | usabilidad, jerarquía (UI-007) y consistencia | no — la provee la app |
| `figma:figma-use` | loop-design, loop-presentacion | escritura correcta en Figma | no — la provee la app |
| `figma:figma-generate-design` | loop-design | traducir una pantalla a Figma | no — la provee la app |
| `figma:figma-design-to-code` | code-exec | valores exactos del diseño al implementar | no — la provee la app |
| `anthropic-skills:frontend-design` | code-exec, loop-design, project-init, project-loop | dirección estética | no |
| `anthropic-skills:ui-ux-pro-max` | code-exec, loop-design, project-init, project-loop | paletas y tipografía | no |
| `animate` | code-exec, loop-design, project-init | motion y transiciones | no — sin licencia |
| `web-design-guidelines` | plan-architect, loop-review | guías de interfaz web | no — sin licencia |
| `accesslint:audit` | plan-architect, loop-review | accesibilidad | no — sin licencia |
| `documentation` | project-loop | documentación al cierre | no |
| `standup` | project-loop | resumen de cierre | no |
| `hyperframes` | loop-presentacion, loop-pitch | la presentación animada del producto | no — solo local |
| `design-taste-frontend` | code-exec, loop-design, project-init, project-loop | que el diseño no parezca una plantilla | **sí** |
| `react-native-best-practices:react-native-best-practices` | code-exec, loop-design, loop-review, project-init | rendimiento y buenas prácticas de React Native | **sí** — vendoreada se cita `react-native-best-practices` (el vendoreo reescribe el nombre) |
| `ponytail:ponytail` | code-exec | que el cambio de la tarea sea el mínimo que la resuelve, y que cada atajo quede anotado con `shortcut:` | **sí** — vendoreada se cita `ponytail` |
| `ponytail:ponytail-audit` | project-loop | auditoría de todo el repo antes de entregar: bugs, riesgos y código que sobra | **sí** — vendoreada se cita `ponytail-audit` |
| `superpowers:brainstorming` | project-init, requirements-analysis | aclarar una idea vaga o dudas de producto | no |
| `superpowers:test-driven-development` | code-exec | test que falla primero en la lógica sin UI | no |
