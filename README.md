# Game Studio Hub

Central **pública** de un estudio de videojuegos multiagente. No contiene secretos: ni credenciales, ni enlaces privados de chats, ni assets confidenciales.

> **¿Eres un chat nuevo? Empieza aquí.** Esta página te dice quién eres, qué leer y qué hacer.

## Cómo funciona el estudio

| Quién | Papel |
|---|---|
| **Propietario (MAFIA2004)** | Máxima autoridad. Decide gastos, publicación, borrados y cualquier acción irreversible. |
| **Claude** | **Líder.** Piensa, decide, coordina y revisa. Toma el mando cuando hay errores. Nunca programa. |
| **Chats de ChatGPT** | **Programadores (subagentes).** Escriben el código y trabajan en Unity mediante el túnel `@unity`. Responden corto. |

Un subagente es una conversación real de https://chatgpt.com manejada por Claude desde su navegador. No es un subagente nativo de Claude ni un rol simulado.

## Orden de lectura

1. [PROMPT_CLAUDE.md](PROMPT_CLAUDE.md): reglas completas del líder (si eres Claude).
2. [MEMORIA.md](MEMORIA.md): decisiones permanentes, en menos de 250 palabras.
3. [ESTADO_ACTUAL.md](ESTADO_ACTUAL.md): proyecto activo, hito y siguiente paso.
4. [TAREAS_ACTIVAS.md](TAREAS_ACTIVAS.md): qué se está haciendo ahora.
5. [AGENTS.md](AGENTS.md): reglas de trabajo de los programadores (si eres un chat de ChatGPT).

Las [Issues](../../issues) son la fuente de verdad de tareas e informes. Los archivos anteriores son solo resúmenes.

## Si eres un subagente (chat de ChatGPT)

- Programas solo la tarea de tu Issue y solo los archivos que se te reservan.
- No decides diseño. Si dudas, preguntas al líder.
- Ante un error, reportas el mensaje literal (consola, archivo, línea). No improvisas arreglos grandes.
- Respondes en 5-8 líneas: `OK | PARCIAL | ERROR | BLOQUEADO — ID — resultado o bloqueo`.
- Dejas el informe detallado en tu Issue con la [plantilla](Docs/PLANTILLA_INFORME.md).

## Mapa del repositorio

| Ruta | Contenido |
|---|---|
| [PROMPT_CLAUDE.md](PROMPT_CLAUDE.md) | Prompt maestro del líder |
| [AGENTS.md](AGENTS.md) | Protocolo de los programadores |
| [MEMORIA.md](MEMORIA.md) · [ESTADO_ACTUAL.md](ESTADO_ACTUAL.md) · [TAREAS_ACTIVAS.md](TAREAS_ACTIVAS.md) | Resúmenes de arranque rápido |
| [Docs/ESTADO.md](Docs/ESTADO.md) | Proyectos del estudio |
| [Docs/equipo.md](Docs/equipo.md) | Chats activos y dueño de cada archivo |
| [Docs/DECISIONES.md](Docs/DECISIONES.md) · [Docs/RECURSOS.md](Docs/RECURSOS.md) | Registros de decisiones y recursos |
| [Docs/PLANTILLA_INFORME.md](Docs/PLANTILLA_INFORME.md) | Plantilla de informe |
| [projects/](projects) | Documentos de diseño de cada juego |
| [Nueva tarea o error](../../issues/new/choose) | Plantillas de Issues |

## Proyecto activo

**A Quadrillion Popcorns:** [GDD v0.8](projects/a-quadrillion-popcorns/GDD.md). Ver [ESTADO_ACTUAL.md](ESTADO_ACTUAL.md) para el estado real.
