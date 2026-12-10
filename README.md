# proyecto-loop

Arsenal de skills encadenadas estilo **loop** para arrancar y avanzar proyectos
nuevos de forma iterativa, reanudable y auditable. **Mobile-first** (Expo/React
Native por defecto), con capa web.

## El loop (7 etapas)

```
(1) inicio → (2) análisis → (3) diseño → ⏸ revisión humana → (4) plan → (5) reglas
                                                                            │
        ┌───────────────────────────────────────────────────────────────────┘
        └→ (6) ejecución → (7) revisión → (8) test → (9) seguridad
                  ▲                          │            │
                  └──────── (10) corrección ◀┴────────────┘
        (pasa) → ¿más tareas? → sí ↑ · no → entrega → loop-ship (manual)
```

## Skills

| # | Skill | Etapa | Qué hace |
|---|-------|-------|----------|
| 1 | `proyecto-loop:project-init` | Inicio | Scaffold + tooling + CI + Tier 1 (Sentry/Supabase) + arranca `.loop/` |
| 2 | `proyecto-loop:requirements-analysis` | Análisis | Épicas/historias, criterios, riesgos, preguntas abiertas |
| 3 | `proyecto-loop:loop-design` | Diseño | Dirección estética, design system y pantallas en Figma; deja el mapa pantalla ↔ nodo |
| 3b | `proyecto-loop:loop-presentacion` | Presentación | Con las pantallas aprobadas: guion, storyboard en Figma y pieza animada con HyperFrames |
| 4 | `proyecto-loop:plan-architect` | Plan | Arquitectura + ADRs + tareas atómicas, desglosadas por pantalla |
| 5 | `proyecto-loop:loop-rules` | Reglas | Instala las convenciones del stack desde `dev-substrate`, ancladas al repo |
| 6 | `proyecto-loop:code-exec` | Ejecución | Implementa la siguiente tarea + commit atómico |
| 7 | `proyecto-loop:loop-review` | Revisión | Corre los revisores de la tarea en subagente y deja los hallazgos en `review-log.md` |
| 8 | `proyecto-loop:loop-verify` | Test | Corre la verificación real, guarda evidencia en `.loop/test-*.log` |
| 9 | `proyecto-loop:loop-security` | Seguridad | Revisa el diff si toca auth, tenant, dinero o secretos |
| 10 | `proyecto-loop:fix-loop` | Corrección | Prioriza hallazgos, corrige, re-testea |
| 11 | `proyecto-loop:project-loop` | Orquestador | Driver full-auto del ciclo completo |
| 12 | `proyecto-loop:loop-ship` | Entrega | Despliegue al servidor. **Manual: toca producción** |
| 13 | `proyecto-loop:loop-adopt` | Entrada brownfield | Reconstruye `.loop/` en un repo que ya existe |
| 14 | `proyecto-loop:loop-status` | — | Lectura barata del estado (haiku, solo lectura) |
| 15 | `proyecto-loop:loop-pitch` | — | Presentación del producto con HyperFrames, usando el design system real. **Manual** |
| 17 | `proyecto-loop:loop-doctor` | — | Verifica que la máquina tenga todo lo que el loop usa e instala lo que falta; actualiza el plugin. **Manual** |
| 16 | `proyecto-loop:loop-actualizar` | — | Trae una versión nueva del loop a un proyecto con el loop vendoreado |

Reusa del plugin `engineering`: `code-review` (dentro de `loop-review`), `debug` (fix-loop),
y `deploy-checklist`/`documentation`/`standup` al cierre. La etapa de test dejó de
delegarse: la cubre `loop-verify`, que exige evidencia ejecutada.
Backbone de metodología opcional: **Superpowers** (TDD, debug 4-fases, brainstorm).

**Skills de apoyo por etapa (v0.8.1).** Cada etapa las invoca con la herramienta Skill y
por su nombre completo; si una falta, lo anota en `state.md` y sigue.

| Etapa | Skills |
|-------|--------|
| `project-init` | `superpowers:brainstorming` (idea vaga), `anthropic-skills:frontend-design`, `design-taste-frontend`, `anthropic-skills:ui-ux-pro-max`, `animate`, `react-native-best-practices:react-native-best-practices` (mobile) |
| `requirements-analysis` | `superpowers:brainstorming` (dudas de producto) |
| `loop-design` | las tres de diseño (si no hay `aesthetic`) + `animate` para los tokens de motion |
| `code-exec` | siempre: `ponytail:ponytail`; UI: diseño + `animate`; lógica: `superpowers:test-driven-development` |

`scripts/verificar-arsenal.py` falla si una skill cita otra por un nombre corto que la
herramienta Skill no resuelve.

## Novedades de v0.12.0: el departamento

- **El modelo de cada tarea sale de su `nivel`.** `plan-architect` marca cada tarea como
  `junior`, `estandar` o `senior`; `project-loop` la implementa, la corrige y la revisa
  con el modelo que le toca, y **revisa siempre un nivel arriba**. El reparto está en
  [`references/departamento.md`](references/departamento.md).
- **El gerente (fable)** hace el análisis y el plan, decide qué hacer con una tarea que
  sigue en rojo a la tercera vuelta (replantear, partir o bloquear) y da el visto bueno
  de entrega.
- **Hallazgos preexistentes aparte.** Un hallazgo bloquea una tarea solo si su diff lo
  introduce o lo empeora. Lo que ya estaba va a la sección **Preexistentes** de
  `review-log.md`: no lo corrige `fix-loop` y sale en el reporte de entrega.
- **El tope de vueltas lo lleva `project-loop`**: cuenta cada despacho de `fix-loop`,
  sea cual sea el motivo.
- **`ponytail` en el ciclo.** `code-exec` la invoca antes de implementar: el cambio de
  cada tarea es el mínimo que la resuelve, y cada atajo queda anotado con `shortcut:` y
  listado en el reporte de entrega. Se vendorea junto con `ponytail-audit`.
- **Estilos de ilustración para video**: un catálogo de cinco, elegido una vez por
  proyecto, para aperturas, cierres y personajes
  ([`references/estilos-video.md`](references/estilos-video.md)).

## Novedades de v0.11.1

- **Las etapas responden con una plantilla fija** de campos de una línea, no con un
  resumen libre. Con "máximo 10 líneas" devolvían de 18 a 43; `loop-security`, de 56 a 74.
- **El código de una tarea del plan lo escribe `code-exec`, siempre.** La herramienta
  Agent queda para tareas operativas.
- **`loop-security` es de solo lectura:** devuelve una línea por hallazgo y el
  orquestador la registra en `review-log.md`.
- **Tres reglas de UI nuevas:** UI-011 (estados `parcial` y `sin-conexion`), UI-012
  (confirmación proporcional al peor error de la pantalla) y UI-013 (tablas como lista y
  montos completos por debajo de 640 px).

## Novedades de v0.11.0

- **`loop-doctor`** y `herramientas/preparar-maquina.sh`: una máquina nueva queda lista
  con un comando. Cada cosa sale como `OK`, `FALTA`, `AVISO` o `NO VERIFICADO`, e instala
  plugins, skills sueltas, herramientas y variables de entorno.

## Novedades de v0.10.0

- **La propuesta estética se ve en Figma el primer día.** `project-init` invoca
  `loop-design` en modo `propuesta`: 3 variantes de la dirección sobre 2 pantallas
  representativas, a elegir antes del análisis.
- **La presentación del producto, antes de construirlo.** Etapa nueva `loop-presentacion`,
  entre la aprobación del diseño y el plan: guion, storyboard en el mismo archivo de Figma
  (con las pantallas reales como instancias) y pieza animada con HyperFrames. Pregunta
  antes de renderizar. `loop-pitch` la retoma al entregar, con el producto real.
- **Base de estilo mobile** (`references/mobile-style.md`): toda app mobile parte del
  mismo lenguaje visual —superficies blandas, navegación flotante, mucho aire— y del
  mismo rigor de sistema —tokens de una fuente, preset por superficie, estado con texto,
  iconos vectoriales—. Cada producto decide paleta, tipografía y su elemento firma.

## Novedades de v0.9.2

- **El orquestador no implementa, tampoco para destrabar.** Deuda `[d]` → `loop-verify`
  con `saldar deuda`; artefacto que falta (un flow e2e) → tarea nueva para `code-exec`;
  tarea operativa contra un servidor → una persona o `loop-ship`, o un subagente si el
  usuario la autoriza.
- **Etapa `entrega-bloqueada`:** el alto cuando no queda tarea ejecutable pero hay `[d]`,
  `[!]` o decisiones abiertas.
- **Los `NO VERIFICADO` van siempre a `review-log.md`**, que es lo que lee el reporte de
  entrega. Resúmenes de etapa de 10 líneas como máximo.

## Novedades de v0.9.1

- **Lo que una etapa dice que corrió, se comprueba.** `code-exec` y `loop-review` cierran
  su resumen con `Skills invocadas: …`, con los nombres que de verdad pasaron a la
  herramienta Skill. Si falta la que la tarea pedía, `project-loop` deja una línea
  `NO VERIFICADO` que sale en la entrega. No existe el revisor "inline".
- **UI-010 · Nada de formularios inline:** alta y edición van en pantalla, panel o diálogo
  propio, nunca dentro de una fila, lista o tarjeta.

## Novedades de v0.9.0: el loop en la nube

- **Vendoreo:** `scripts/vendorear.py` copia el loop al `.claude/` de un proyecto, para que
  corra en una sesión cloud sin los plugins de la máquina. Las skills de terceros viajan
  fijadas por commit y con su licencia (`terceros.json`); sus citas pasan a nombre corto.
- **Degradación explícita:** si una skill externa no está, la etapa deja una línea
  `NO VERIFICADO` en `review-log.md` y `project-loop` la lista en la entrega
  (`references/dependencias-externas.md`).
- **Deuda de dispositivos `[d]`:** una tarea verde en código pero sin la matriz de cuatro
  dispositivos avanza, y la deuda bloquea la entrega.
- **`loop-actualizar`** y la plantilla que se regenera con cada tag.

## Consumo de tokens: el departamento

El loop reparte los modelos como un equipo de desarrollo. La tabla completa y sus
reglas están en [`references/departamento.md`](references/departamento.md); el validador
la compara con el encabezado de cada skill.

| Rol | Modelo | Qué hace |
|-----|--------|----------|
| gerente | fable | análisis y plan; vuelve si una tarea sigue en rojo a la 3.ª vuelta, y para el visto bueno de entrega |
| supervisor | opus | revisa, diseña, diagnostica (`deep-debugger` en la 2.ª vuelta roja) y audita seguridad |
| ejecutor | sonnet | implementa, corrige y verifica; `project-loop` coordina |
| junior | haiku | estado, reglas, diagnóstico del entorno y las tareas `junior` |

Cada tarea del plan lleva un `nivel` que decide su modelo, y **revisa siempre un nivel
arriba del que implementó**:

| Nivel | Implementa y corrige | Revisa |
|-------|----------------------|--------|
| `junior` (docs, config, cambios mecánicos) | haiku | sonnet |
| `estandar` | sonnet | opus |
| `senior` (auth, dinero, migraciones, concurrencia) | opus | opus + `loop-security` |

- Cada etapa que corre en subagente devuelve **un resumen**; el detalle queda en `.loop/`.
- Tope por tarea: `deep-debugger` en `iteracion = 2`; en `iteracion = 3` decide el gerente (replantear, partir o bloquear), una sola vez.
- `design:design-critique` corre solo en pantallas nuevas o con cambio de layout.
- **El `model:` de una skill dura un turno.** Si la conversación sigue después (una
  respuesta tuya, una pregunta en texto), vuelve el modelo de la sesión. Por eso las
  skills preguntan con `AskUserQuestion`, que no cierra el turno. Para que el loop corra
  barato de punta a punta, abrí la sesión en sonnet: en la app de escritorio cada
  despacho de una etapa cierra el turno, así que ahí el coordinador corre siempre con el
  modelo de la sesión. Si no es sonnet, `project-loop` lo avisa una vez.

## Convenciones de v0.7.0

- **Estructura estándar de proyecto** — monorepo con workspaces, definido en
  `templates/estructura/monorepo.md`. Fuente única: ninguna skill la describe por su
  cuenta. Lo que el proyecto no usa, no se crea.
- **Matriz de dispositivos** — cada tarea se verifica con Maestro en teléfono y tablet de
  Android e iOS. Se corren **por pares** (primero Android, después iOS), nunca los cuatro
  vivos a la vez, y el rebuild nativo solo ocurre si cambió algo nativo.
- **Catálogo de reglas de UI** — `references/ui-patterns.md`, con cada regla marcada
  `[chequeable]` o `[principio]`. Lo consultan `loop-design` y `code-exec`.
- **Estructura del archivo de Figma** — páginas fijas numeradas y frames nombrados
  `<id de historia> · <Pantalla> · <estado>`, que es la clave del mapa que consume la
  implementación.

## Mecanismo de estado

Cada proyecto lleva una carpeta `.loop/` (plantillas en `templates/loop/`):
`state.md` (control), `analysis.md`, `plan.md`, `adr/`, `review-log.md`, `stack.md`.
Toda skill **lee** el estado y **escribe** su salida → el loop es reanudable.

## Uso

1. `proyecto-loop:project-init` para arrancar el repo.
2. `proyecto-loop:project-loop` para que el ciclo corra full-auto hasta agotar el plan
   (se detiene solo al fallar o terminar).

O corre las skills una a una siguiendo la columna "Etapa".

## Instalación en una máquina nueva

1. Agregar el marketplace e instalar el plugin. Desde la app de escritorio: **+ → Add
   marketplace from GitHub** → `jhon2397/proyecto-loop`, e instalar `proyecto-loop` y
   `dev-substrate`. O desde la terminal:

   ```bash
   claude plugin marketplace add https://github.com/jhon2397/proyecto-loop.git
   claude plugin install proyecto-loop@proyecto-loop-local
   claude plugin install dev-substrate@proyecto-loop-local
   ```

2. Abrir una sesión nueva y correr **`/proyecto-loop:loop-doctor`**. Verifica plugins,
   skills de apoyo, herramientas, entorno y Figma, y ofrece instalar lo que falta.

El verificador también corre solo, sin sesión:

```bash
bash herramientas/preparar-maquina.sh              # verifica
bash herramientas/preparar-maquina.sh --instalar   # instala lo que se puede
bash herramientas/preparar-maquina.sh --actualizar # trae la última versión del loop
```

No instala Xcode, Docker Desktop, los emuladores de Android, la conexión de Figma ni las
skills que provee la cuenta: las informa y dice dónde se resuelven.
