# Tareas activas

**Última revisión:** 2026-12-11. Proyecto: `pop pop` (repo privado `MAFIA2004/pop-pop`).

| ID | Agente | Estado | Archivos reservados | Dependencia | Siguiente acción |
|---|---|---|---|---|---|
| PP-002 (#1) | PP-U1 | APROBADA (falta commit) | `Assets/_Project/**` | — | Commit pendiente: ningún agente tiene git |
| PP-004 | PP-B1 | APROBADA | `Docs/arte/blender/**` | PP-003 | Planta LOD0 5.500 / LOD1 1.000 tri |
| PP-005 | PP-U1 | APROBADA | `Assets/_Project/**` | PP-004 | 20 plantas integradas con LOD y collider |
| PP-006 | PP-C1 + líder | APROBADA | concepto + GLB Hunyuan | — | Horno 487.244 caras / 358.864 vértices |
| PP-008 | PP-B1 | APROBADA | `Docs/arte/blender/**` | PP-006 | Horno LOD0 11.000 / LOD1 2.499 tri, 2,2 m, sockets Hopper y Output verificados |
| PP-007 | PP-U1 | BLOQUEADA | `Assets/_Project/**`; turno exclusivo de Unity | PP-005 | Código escrito (GrainBag, PlantState, jugador, cosecha, HUD, tests). Unity colgado en «Reloading Domain» (0 % CPU); requiere reinicio del editor por el propietario |
| PP-009 | PP-U1 | PENDIENTE | `Assets/_Project/**` | PP-007, PP-008 | Integrar horno (10/s) con sockets |

Riesgo: LOD1 del horno tiene 347 aristas no manifold; solo apto para distancia.
Mantener solo tareas activas y bloqueos (máximo 20 entradas).
