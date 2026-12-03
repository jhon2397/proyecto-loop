---
name: plan-architect
description: >-
  Define la arquitectura y genera un plan de implementación en tareas atómicas
  ordenadas por dependencia, cada una con criterio de "done" y tests esperados;
  registra decisiones como ADRs y elige vendors por slot de servicio. Trigger tras
  requirements-analysis o "arma el plan", "diseña la arquitectura", "desglosa en tareas".
  Es la etapa (3) del arsenal proyecto-loop.
model: fable
effort: high
---

# plan-architect — Etapa (3) Plan

> **Skills externas:** esta etapa invoca skills que no son del loop. Antes de usar
> cualquiera, seguí `${CLAUDE_PLUGIN_ROOT}/references/dependencias-externas.md`: si no
> está disponible en este entorno, se registra como NO VERIFICADO, nunca se saltea callada.

Transformas `analysis.md` en un plan ejecutable y decisiones de arquitectura
trazables.

## 0. Reanudar
- Lee `.loop/state.md` y `.loop/analysis.md`. Si `plan.md` ya existe,
  **actualízalo** (añade/replanifica tareas) en vez de reescribir; conserva el
  estado `[x]/[~]/[d]/[!]` de tareas ya tocadas. Una tarea `[d]` conserva también su
  fila en `.loop/deuda-dispositivos.md`: replanificar no salda deuda.

## 1. Arquitectura
- Define la arquitectura de alto nivel. Apóyate en `engineering:architecture`
  (ADR) y `engineering:system-design` si están disponibles.
- Por cada decisión relevante (framework, navegación, capa de datos, estado,
  vendor de un slot) crea un **ADR** en `.loop/adr/ADR-00X-*.md` con contexto,
  opciones, decisión y consecuencias.

## 2. Slots de servicio → vendor (stack.md)
- Decide vendor por slot según "qué tan caro es retrofittear":
  - Tier 1 ya cableado por project-init (Sentry, Supabase) — confirma/ajusta.
  - **El hosting de Supabase ya viene decidido** por `project-init` (`supabase_hosting` en
    `state.md`): self-hosted en el servidor interno, o cloud. Escribí su **ADR** acá —
    contexto, las dos opciones, la decisión y sus consecuencias operativas (quién hace
    backups, qué pasa en un corte). Si el campo está vacío, **no planifiques
    infraestructura**: pará y pedí la decisión. Es cara de revertir una vez que hay datos.
  - Tier 2 (pagos, email) — elige solo si una historia lo exige; recuerda: **mobile
    digital → RevenueCat + IAP, no Stripe**; Stripe solo físico/web; email de auth
    lo cubre Supabase.
- Registra cada elección en `.loop/stack.md` enlazando su ADR.

## 3. Plan de tareas (plan.md)
Copia `${CLAUDE_PLUGIN_ROOT}/templates/loop/plan.md` a `.loop/plan.md` y genera
**tareas atómicas** (`T-001`, `T-002`, …):
- Ordenadas por **dependencia** (`depende_de`), las independientes primero.
- Cada tarea: criterio **done** verificable, **tests** esperados, archivos estimados.
- **Cada tarea lleva su `nivel`**, que decide con qué modelo se implementa y quién la
  revisa (tabla en `project-loop`, sección 1.b):
  - `junior` — documentación, configuración, textos, cambios mecánicos sin lógica nueva.
  - `estandar` — lo normal: una rebanada vertical con su test.
  - `senior` — autenticación, autorización, aislamiento de tenant, dinero, migraciones
    de datos, concurrencia.

  En la duda, el nivel de arriba: una tarea mal bajada a `junior` cuesta una vuelta de
  corrección; una mal subida cuesta solo tokens.
- Granularidad: una tarea ≈ un commit revisable. Si algo no cabe en un commit, pártelo.
- **Cada tarea es una rebanada vertical**: pantalla + adaptador + datos + test. Nunca un
  fragmento que deje la app sin arrancar. Si algo no entra en una rebanada, partilo en
  rebanadas más chicas — **no en capas horizontales**. Una tarea "crear todos los modelos"
  seguida de otra "crear todas las pantallas" deja el proyecto sin poder levantarse
  durante la mitad del plan, y rompe el gate de verificación de cada tarea.
- **El plan completo llega de scaffold a producto usable.** Lo que se difiere va al
  backlog explícito de `plan.md` **con una línea de por qué**. No se admiten huecos
  implícitos para "después": si no está en las tareas ni en el backlog, no existe.
- Cubre las historias de `analysis.md`.
- **Cada tarea nombra la historia o el criterio de aceptación que la pide.** Una tarea
  que no responde a ninguno —una opción configurable, una abstracción "por si después",
  un panel que nadie pidió— no entra al plan: va al backlog con su línea de por qué, o
  se borra. Es el punto más barato para recortar: acá cuesta una línea; en ejecución,
  una vuelta entera del ciclo.
- **Si el proyecto tiene UI:** el design system y las pantallas ya vienen decididos de
  la etapa de diseño. Leé `.loop/design.md` y **desglosá las tareas por pantalla**,
  anotando en cada una el **nodo de Figma** que le corresponde y los estados que tiene
  que cubrir (default, vacio, carga, error). El nombre del frame **se deriva, no se adivina**:
  `<id de historia> · <Pantalla> · <estado>`, con el id tal como quedó en `analysis.md`.
  Si no encontrás el frame con ese nombre, el problema es el mapa, no el nombre: pará y
  reportalo en vez de implementar contra una pantalla que no existe. La primera tarea de UI es **llevar los tokens de
  `.loop/design-system.md` al código** (tema, escala, componentes base); las de pantallas
  dependen de ella (`depende_de`).
- Si `.loop/design.md` no existe y el proyecto tiene UI, avisá: falta correr `loop-design`.
  Desglosar pantallas sin diseño es planificar a ciegas.
- Para cada tarea de UI, el criterio **done** incluye **calidad visual + consistencia con
  el design system**, y sus checks incluyen **crítica de diseño** (`design:design-critique`)
  y a11y (`accesslint:audit` / `web-design-guidelines`), no solo el comportamiento.

## 4. Cierre
- Actualiza `state.md`: `plan.md = listo`, conteo de ADRs, **tarea_activa = T-001**,
  **etapa = ejecucion**, bitácora.
- Sugiere la siguiente skill: `loop-rules` (una sola vez, para instalar las
  convenciones del stack) y después `code-exec`. Si corre `project-loop`, devuelve control.
