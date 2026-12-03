# El departamento: quién hace qué, y con qué modelo

El loop reparte el trabajo como un equipo de desarrollo: pocos deciden, algunos
controlan, la mayoría ejecuta. Cuanto más caro es equivocarse en una decisión, más
capaz es el modelo que la toma; cuanto más se repite un paso, más barato es el que lo hace.

## Roles

Esta tabla es la única fuente del reparto. `scripts/verificar-arsenal.py` compara cada
fila con el `model:` del encabezado de la skill o del agente: para cambiar un modelo se
tocan la fila y el encabezado, y el validador avisa si quedaron distintos.

| Rol | Modelo | Etapas y agentes |
|-----|--------|------------------|
| gerente | fable | `requirements-analysis`, `plan-architect` |
| supervisor | opus | `loop-review`, `loop-design`, `loop-presentacion`, `loop-adopt`, `architect`, `deep-debugger`, `security-reviewer` |
| ejecutor | sonnet | `project-loop`, `project-init`, `code-exec`, `fix-loop`, `loop-verify`, `loop-ship`, `loop-pitch` |
| junior | haiku | `loop-status`, `loop-rules`, `loop-doctor` |

- **El gerente no corre el bucle.** Decide qué se construye (análisis y plan) y vuelve
  solo por excepción: una tarea que sigue en rojo a la tercera vuelta, y el visto bueno
  de entrega. En esos dos casos lo lanza `project-loop` con el agente `architect` y
  `model: fable`.
- **`project-loop` coordina, no decide.** Va en sonnet porque es el que más llamadas
  hace: en un modelo caro, cada vuelta del ciclo se paga de nuevo.
- **`loop-verify` no baja a haiku.** Un verde falso es el error más caro del ciclo.

## El modelo de una tarea

Para `code-exec`, `fix-loop` y `loop-review` el modelo del encabezado vale solo cuando
una persona las invoca directo. Dentro del ciclo lo decide el `nivel` de la tarea
(`junior`, `estandar`, `senior`), que pone `plan-architect`: la tabla y la forma de
despacharlas están en `project-loop`, sección 1.b. La regla es que **revisa siempre un
nivel arriba del que implementó**.

Por eso esas tres skills no llevan `context: fork`: una skill con subagente propio corre
siempre con el modelo de su encabezado, lo invoque quien lo invoque (medido: invocada
desde un subagente en haiku, corrió en sonnet).
