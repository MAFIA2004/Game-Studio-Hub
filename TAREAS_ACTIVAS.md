# Tareas activas

**Última revisión:** 2026-12-11. Proyecto: `pop pop` (repo privado `MAFIA2004/pop-pop`).

| ID | Agente | Estado | Archivos reservados | Dependencia | Siguiente acción |
|---|---|---|---|---|---|
| PP-002 (#1) | PP-U1 | APROBADA (falta commit) | `Assets/_Project/**` | — | Commit pendiente: ningún agente tiene git |
| PP-004..011 | varios | APROBADAS | — | — | Planta, horno, jugador, cosecha, horno jugable, regresión 11/11 + 2/2 |
| PP-010 | PP-C1 + líder | APROBADA | — | — | Estación de pedidos: concepto + Hunyuan 478.088 caras. Cuota Hunyuan hoy: 2 |
| PP-012 | PP-B1 | APROBADA | — | PP-010 | Verificado por el líder: LOD0 12.996 tri, LOD1 2.697, 3,00 x 2,60 x 1,17 m, base 0, sockets Deposit/OrderContainer/Panel, 3 texturas |
| PP-013 | PP-U1 | BLOQUEADA | `Assets/_Project/**`; turno de Unity | PP-009 | Economía (Wallet BigInteger, OrderBook C01/C02, BAG1, guardado JSON) escrita y compilada sin errores. Tests no ejecutados: diálogo modal "Scene(s) Have Been Modified" en Unity bloquea el runner |
| PP-014 | PP-C1 | APROBADA (concepto) | — | — | Palomita individual 1254x1254 fondo negro. Siguiente: Hunyuan + Blender (pieza ligera para el pool) |
| PP-015 | PP-U1 | PENDIENTE | `Assets/_Project/**` | PP-012, PP-013 | Integrar estación PP-012 en el muelle usando los sockets |

Lecciones: la herramienta de tests del MCP falla ("preflight failed"); usar siempre el runner propio. Antes de lanzar tests, guardar la escena para que no salte el diálogo modal.
Mantener solo tareas activas y bloqueos (máximo 20 entradas).
