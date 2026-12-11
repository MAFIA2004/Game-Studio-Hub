# Tareas activas

**Última revisión:** 2026-12-11. Proyecto: `pop pop` (repo privado `MAFIA2004/pop-pop`).

| ID | Agente | Estado | Archivos reservados | Dependencia | Siguiente acción |
|---|---|---|---|---|---|
| PP-002 (#1) | PP-U1 | APROBADA (falta commit) | `Assets/_Project/**` | — | Commit pendiente: ningún agente tiene git |
| PP-004/005/006/008 | varios | APROBADAS | — | — | Planta y horno: modelos optimizados e integrados |
| PP-007 / PP-009 | PP-U1 | APROBADAS | — | — | Cosecha y horno jugables |
| PP-011 | PP-U1 | APROBADA | — | — | Regresión completa: EditMode 11/11, PlayMode 2/2 (XML leídos por el líder) |
| PP-010 | PP-C1 + líder | APROBADA | — | — | Estación de pedidos: concepto + Hunyuan 478.088 caras / 410.526 vértices. Cuota Hunyuan hoy: 2 restantes |
| PP-012 | PP-B1 | EN PROGRESO | `Docs/arte/blender/**`; turno de Blender | PP-010 | LOD0 10-14k / LOD1 2-3k, sockets Deposit, OrderContainer, Panel |
| PP-013 | PP-U1 | PENDIENTE | `Assets/_Project/**` | PP-012 | Pedido C01 (100), monedas, tienda BAG1 40, saldo 85, C02, guardado |

Pendientes de pulido: palomitas visibles son esferas provisionales; recinto de recogida gris.
Nota técnica: el callback de resultados de test se pierde con la recarga al entrar en Play; Unity guarda igualmente en LocalLow/DefaultCompany/pop pop/TestResults.xml.
Mantener solo tareas activas y bloqueos (máximo 20 entradas).
