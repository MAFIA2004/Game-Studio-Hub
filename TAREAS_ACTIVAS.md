# Tareas activas

**Última revisión:** 2026-12-11. Proyecto: `pop pop` (repo privado `MAFIA2004/pop-pop`).

| ID | Agente | Estado | Archivos reservados | Dependencia | Siguiente acción |
|---|---|---|---|---|---|
| PP-002 (#1) | PP-U1 | APROBADA (falta commit) | `Assets/_Project/**` | — | Commit pendiente: ningún agente tiene git |
| PP-004 / PP-005 | PP-B1 / PP-U1 | APROBADAS | — | — | Planta optimizada e integrada (20 instancias) |
| PP-006 / PP-008 | PP-C1 + líder / PP-B1 | APROBADAS | — | — | Horno LOD0 11.000 / LOD1 2.499 tri con sockets |
| PP-007 | PP-U1 | APROBADA | — | PP-005 | Jugador FPS, cosecha 12 granos, regeneración 12,10 s, bolsa 60/60, parcela 9×9. Tests EditMode 6/6 y PlayMode 1/1 (XML leído por el líder). 254 FPS en editor. HUD corregido (fuente) |
| PP-009 | PP-U1 | EN PROGRESO | `Assets/_Project/**`; turno exclusivo de Unity | PP-007, PP-008 | Horno: depósito de grano, 10/s, palomitas visibles por salida, recogida |

Incidencias: Unity se colgó en «Reloading Domain» (reiniciado por el líder con permiso). La herramienta de tests del MCP falla en preflight: usar `PP007Runner`. El MCP prohibe `System.Reflection` y `System.Diagnostics.Process`.
Mantener solo tareas activas y bloqueos (máximo 20 entradas).
