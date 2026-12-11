# Tareas activas

**Última revisión:** 2026-12-11. Proyecto: `pop pop` (repo privado `MAFIA2004/pop-pop`).

| ID | Agente | Estado | Archivos reservados | Dependencia | Siguiente acción |
|---|---|---|---|---|---|
| PP-002 (#1) | PP-U1 | APROBADA (falta commit) | `Assets/_Project/**` | — | Commit pendiente: ningún agente tiene git |
| PP-004..012 | varios | APROBADAS | — | — | Planta, horno, muelle (arte), jugador, cosecha, horno jugable, regresión |
| PP-013 | PP-U1 | APROBADA | — | PP-009 | Economía verificada por el líder: EditMode 5/5 (ExactAcceptanceFlow), PlayMode FullEconomyFlow 1/1: entregar 60 -> 60 monedas, BAG1 -> 20 y capacidad 180, entregar 40 -> 85, C02 0/250 desbloqueado, guardado aislado |
| PP-014 | PP-C1 | APROBADA (concepto) | — | — | Palomita: falta Hunyuan + Blender |
| PP-015 | PP-U1 | EN PROGRESO | `Assets/_Project/**`; turno de Unity | PP-012, PP-013 | Integrar estación PP-012 con sockets; tablón del pedido legible sobre Socket_Panel |

Pulido pendiente: tablón de pedido con texto pequeño; muelle, tienda y recinto de recogida aún con placeholders grises; palomitas son esferas.
Lecciones: usar siempre el runner propio (la herramienta de tests del MCP falla) y guardar la escena antes de lanzar tests (si no, diálogo modal).
Mantener solo tareas activas y bloqueos (máximo 20 entradas).
