# Estado actual

**Última revisión:** 2026-12-10 (noche).

## Proyecto activo
**Pop Pop** (A Quadrillion Popcorns). Diseño: [GDD v0.8](projects/a-quadrillion-popcorns/GDD.md).

## Decisión del propietario (2026-12-10)
Se **arranca desde cero** en un proyecto nuevo. El anterior (`UnityProjects\poppop`, repo `MAFIA2004/poppop`, tareas T-xxx) queda como **referencia histórica intacta**: no se reutiliza código ni se mezclan rutas ni IDs.

## Proyecto Unity oficial (verificado)
- Carpeta: `Documents\UnityProjects\pop pop` (con espacio). Repo privado `MAFIA2004/pop-pop`, rama `main`.
- Unity 6000.0.85f2, URP 17.0.4, Input System 1.20.0. MCP oficial de Unity (`com.unity.ai.assistant`).
- Cambios locales previos sin confirmar (no son de los agentes): se dejan intactos hasta que el propietario decida.
- IDs nuevos: **PP-xxx**.

## Verificado
- **PP-001 piloto (OK):** chat de ChatGPT (Chat, Alta, `@unity`) leyó ruta, versión, escena `SampleScene` (sin cambios), modo Edit, consola 0 errores. Comprobado después con `git status`: nada modificado.
- Acceso a ChatGPT y Hunyuan 3D: OK. Hunyuan: 5 generaciones al día. **Discrepancia:** el selector «模型面数» cuenta **caras**, no vértices (opciones 2M/1.5M/1M/500k/50k). Se usará 500k caras.

## En curso (P0)
- PP-002 (PP-U1): estructura del proyecto y escena greybox de tres zonas.
- PP-003 (PP-C1): guía de estilo y concepto de la planta de maíz (imagen sobre fondo negro).
- Las Issues las crean los propios agentes con la app GitHub; el líder lo verifica.

## Siguiente paso
Verificar PP-002/PP-003 → aprobar concepto → Hunyuan → revisión en Blender → integración → P1.
