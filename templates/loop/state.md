# Loop State

> Archivo de control del loop. Lo leen y actualizan TODAS las skills del arsenal.
> No borrar. Es la fuente de verdad para reanudar el ciclo sin perder contexto.

## Meta
- **proyecto:** <nombre>
- **platform:** mobile | web | full-stack | data        # 95% mobile por defecto
- **mobile:** si | no                                   # lo PREGUNTA project-init, no lo infiere
- **supabase_hosting:** self-hosted | cloud | n/a       # dónde corre Supabase en PRODUCCIÓN
- **stack:** <p.ej. Expo/React Native + Supabase>
- **aesthetic:** <dirección estética COMPLETA: tono, densidad, tipografía, principios (frontend-design + design-taste-frontend). No solo un color. En mobile parte de references/mobile-style.md.>
- **estilo_video:** <estilo de references/estilos-video.md, o "sin elegir">   # lo deja loop-presentacion o loop-pitch
- **figma:** <link y fileKey del archivo de diseño del proyecto, o "pendiente">   # lo deja loop-design
- **autonomía:** full-auto | checkpoint-tras-review

## Estado actual
- **etapa:** inicio | analisis | diseno | diseno-revision | presentacion | plan | reglas | ejecucion | revision | test | seguridad | correccion | entrega | entrega-bloqueada
- **tarea_activa:** <id y título de la tarea de plan.md, o "—">
- **iteracion:** <n>            # veces que se despachó fix-loop para la tarea activa; la lleva project-loop
- **ultima_skill:** <nombre>    # qué skill escribió por última vez
- **timestamp:** <YYYY-MM-DD>
- **matriz_dispositivos:** <estado de los 4: listos | parcial (cuáles) | sin preparar>
- **deuda_dispositivos:** <n>   # tareas en [d]: verdes en código, sin verificar en dispositivos

## Artefactos
- analysis.md: pendiente | listo
- plan.md: pendiente | listo
- stack.md: pendiente | listo
- design-system.md: pendiente | listo | n/a (sin UI)
- docs/pitch/: pendiente | storyboard | pieza armada | renderizada | n/a (sin UI)
- adr/: <conteo de ADRs>
- review-log.md: <conteo de hallazgos abiertos>

## Bitácora (append-only, lo más nuevo arriba)
- <YYYY-MM-DD> · <skill> · <qué hizo / a qué etapa pasó>
