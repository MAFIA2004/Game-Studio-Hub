# A Quadrillion Popcorns — Game Design Document (GDD)
**Versión:** 0.1 · 2026-12-09 · Estado: propuesta de diseño, no implementada ni validada en Play.
**Nombre provisional:** A Quadrillion Popcorns. **Motor propuesto:** Unity 3D + C# (URP), sujeto a confirmación del director. PC, un jugador, primera persona, sin conexión. Referencia conceptual: Quadrillion Carrots; identidad, arte, código y nombres propios originales.
**Meta:** producir 10^15 palomitas acumuladas (quadrillion en escala corta inglesa; mil billones en español de escala larga). No es requisito tenerlas simultáneamente.

## 1. Historia, identidad y gancho
El jugador hereda un puesto de palomitas abandonado junto a un pequeño campo. Una feria exige cantidades cada vez más disparatadas de palomitas. A partir de una mazorca y una máquina antigua, el jugador transforma el lugar en un imperio industrial y finalmente en un laboratorio de maíz imposible. Historia ligera, contada mediante contratos, cambios del escenario y breves mensajes; sin cinemáticas obligatorias.
**Promesa:** hacer reventar una montaña de granos, ver cómo se expande, aspirar una avalancha de palomitas y reinvertir el dinero para repetirlo a una escala mayor. El volumen cambia visiblemente; el sonido y los efectos escalan sin saturar.
Pilares: interacción física directa; transformación espectacular; mejoras perceptibles; automatización progresiva; objetivos cortos y largos. No simulador agrícola realista, no esperas obligatorias largas, no microtransacciones ni monetización diseñada en esta fase.

## 2. Mundo y flujo espacial
Tres áreas contiguas, con rutas iniciales de 5–12 segundos a pie:
- Oeste: campo de 6×6 m (20 plantas de 12 granos de juego cada una), parcelas de expansión, almacén de mazorcas. Recogida directa al inventario de grano; sin minijuego de desgranar.
- Centro: plataforma de vertido, bandeja transparente de granos, máquina térmica inicial y cámara de expansión. El grano amarillo permanece visible en bandeja/silo hasta convertirse. Las palomitas blancas salen de la boquilla y caen a un recinto de recogida; paredes bajas evitan pérdidas. No se mezclan contadores de grano y palomitas.
- Este: depósito de venta, tienda de herramientas, tablero de contratos y garaje de robots. Vender vacía el inventario de palomitas y añade monedas. Más adelante cintas enlazan las áreas y reducen recorridos.
Parcelas, hornos, silos y pisos se abren físicamente; el jugador ve el crecimiento. Desbloqueo por sectores, nunca laberintos artificiales. La cámara de explosión permite lanzar una reacción manual segura de fantasía sin pretender representar procesos industriales reales.

## 3. Bucle y reglas de recursos
1. Mantener interacción sobre planta para recoger hasta 12 granos; planta se regenera a los 12 s (temporizador por planta, no por grano).
2. Transportar grano en bolsa (capacidad inicial 60), depositar manteniendo interacción en la tolva.
3. Encender máquina; consume grano de tolva y genera palomitas (1:1, salvo multiplicadores de variedad). Horno inicial procesa 10 granos/s. No consume recursos si salida está llena. Efectos de explosión representan producción confirmada, no la calculan.
4. Recoger del suelo con mano o herramienta; inventario de palomitas inicial 60, separado del grano. Soltar en caja de venta: 1 moneda por palomita normal.
5. Comprar mejoras, expandir campo, automatizar, cumplir contratos, volver a explotar cantidades mayores.
El arranque incluye una máquina básica instalada, 20 plantas, una bolsa y 0 monedas. Primer lote de 60 se vende en ~30–60 s según interacción. Primera compra de 40 monedas inmediatamente accesible. Si hay bloqueo por capacidad, mostrar salida y permitir vaciar depósito; nunca destruir recursos por desbordamiento. Regeneración gratuita, imposible quedarse sin recursos de forma irreversible.

## 4. Controles, sensaciones y feedback
WASD movimiento, ratón mira, E interacción/vertido/venta, clic izquierdo herramienta, 1–4 ranuras, Tab tienda/inventario, Esc pausa. Reasignación de teclas y sensibilidad; FOV 70–100, opciones de desactivar sacudidas, destellos, vibración y blur; subtítulos si hay voz.
Mano: recoger planta o palomitas próximas. Rastrillo: barrer en arco visible hacia un punto. Aspiradora: cono desde la boquilla, estelas y partículas convergentes; nunca limpiar fuera del alcance mostrado. Cañón térmico: barrido de bandeja, convierte granos depositados, no crea ni destruye existencias. Reacción en cadena: pulsación carga y dispara un lote; propagación visual por celdas, conversión confirmada por simulación. Máquinas: mostrar progreso, capacidad, atasco y destino. Sonido en capas (pop individual al principio, grupos y textura continua después), límite de voces y volumen. HUD: monedas, dos inventarios con capacidad, acción contextual, producción/s, objetivo próximo. Tienda muestra coste, efecto actual→nuevo, requisitos y retorno estimado.

## 5. Economía base (monedas del juego, no euros)
Valores provisionales de balance. Compras únicas salvo niveles de mejora. Las tasas son capacidades máximas, no se suman automáticamente salvo máquinas paralelas. Los robots transportan, no generan recursos gratis. Precios y tiempos se validan jugando.

| ID | Compra | Precio | Efecto | Requisito |
|---|---|---:|---|---|
| BAG1 | Bolsa reforzada | 40 | 180 de cada recurso | inicial |
| RAK1 | Rastrillo | 100 | 30 unidades/s, radio 1,5 m, grano y palomita | inicial |
| FIELD1 | Parcela mediana | 180 | +40 plantas, 480 granos por regeneración | inicial |
| OVEN1 | Horno doble | 300 | sustituye horno, 40/s, tolva 400, salida 800 | inicial |
| VAC1 | Aspiradora manual | 550 | 80/s, cono 2,5 m, ambas materias según modo | RAK1 |
| BAG2 | Mochila | 700 | 800 de cada recurso | BAG1 |
| SILO1 | Silo inicial | 1000 | 5.000 granos de almacenamiento de transferencia | OVEN1 |
| HEAT1 | Cañón térmico | 1800 | 200/s en bandeja, consume grano real | OVEN1 |
| BOT1 | Robot recolector | 2500 | 60 granos/s en ruta campo→silo | SILO1 |
| BELT1 | Cinta de alimentación | 3500 | 150 granos/s silo→horno | SILO1 |
| OVEN2 | Horno industrial | 5000 | 350/s, tolva 5.000, salida 10.000 | OVEN1 |
| VAC2 | Aspiradora ciclónica | 6500 | 500/s, cono 5 m | VAC1 |
| BOT2 | Robot de palomitas | 8500 | 180/s salida→venta | BOT1 |
| FIELD2 | Granja industrial | 12000 | +1.000 plantas equivalentes en celdas, 1.000 granos/s nominales | FIELD1 |
| BELT2 | Cinta de venta | 16000 | 1.000 palomitas/s salida→venta | BOT2 |
| CHAIN1 | Reactor en cadena | 25000 | hasta 1.000/s, ráfagas visuales por celdas | HEAT1, OVEN2 |
| FACT1 | Fábrica modular | 60000 | 3.000 granos/s térmicos, capacidad 100.000 | FIELD2, BELT2 |
| GOLD | Semillas doradas | 150000 | nueva zona; 5 palomitas/grano, valor 3 monedas por palomita | FACT1 |
| LAB1 | Laboratorio gigante | 1500000 | módulos masivos, desbloquea variedad gigante | GOLD |
| COSMIC | Sector cósmico | 25000000 | variedad cósmica y megamódulos | LAB1 |
Los módulos de sector incluyen ampliaciones de entrada/salida para evitar que una única cinta inicial limite permanentemente la producción. Cada módulo tiene coste y capacidad configurables.
Fórmulas: coste del siguiente nivel n (n=0 inicial) = ceil(precio_base × 1,75^n); tasa del nivel n = tasa_base × 1,5^n; 10 niveles por módulo de etapa. Capacidades redondeadas a enteros. Compra múltiple calcula suma exacta, nunca solo precio final × cantidad. Cuello de botella de línea automatizada = mínimo de cosecha, transporte de grano, horno y transporte de salida convertido a la misma unidad, aplicando rendimiento de variedad. Monedas/s = palomitas vendidas/s × valor unitario.
Variedades: normal 1 palomita/grano, valor 1; dorada 5, valor 3; gigante 25, valor 10; cósmica 100, valor 50. El color, tamaño y rareza son legibles y tienen iconos; no dependen solo del color.
Contratos no consumen palomitas adicionales: recompensan producción acumulada por hitos (100 → 25 monedas, 1.000 → 200, 10.000 → 1.500, 100.000 → 10.000, 1 millón → 75.000). Una vez por partida por ID. Evitar exploits de recompensas repetidas mediante persistencia atómica.
Ejemplo línea inicial automatizada: 60 grano/s recolector, 150 cinta, 350 horno, 180 salida = 60 palomitas/s normales, hasta 60 monedas/s si no hay pausas. Tras mejorar cultivo y entrada, la salida puede limitar. UI identifica el cuello de botella.
**Metas de balance, no resultados medidos:** primera compra en 1–2 min; primera aspiradora en 5–10 min; primer robot en 15–25 min; circuito automático en 30–60 min; primera fábrica en 60–120 min. Ajustar por playtests. No esperar horas sin una decisión nueva.

## 6. Escalada a 10^15 y prestigio
Etapa 1 puesto manual (0–10 min); etapa 2 herramientas térmicas (10–25 min); etapa 3 automatización (25–60 min); etapa 4 fábrica (1–2 h); etapa 5 laboratorio y sectores (2–4 h objetivo); etapa 6 megafábrica/prestigio (objetivo total 6–12 h, sujeto a simulación).
Cada sector industrial avanzado tiene 10 escalones de volumen abstracto desbloqueados secuencialmente. Multiplicador de capacidad de producción por escalón: ×10; coste de desbloqueo: ceil(25.000.000 × 15^k) con k=0..9, y objetivo de producción de sector anterior. El multiplicador se aplica coherentemente a campo, transporte, horno y salida en el módulo, no solo al horno. Células y cajas representan lotes, no objetos individuales. Ganancia y coste se balancean con simulación antes de aprobar. Prestigio opcional a partir de 10^9 acumuladas: reinicia economía y mejoras de partida tras confirmación; conserva estadísticas, cosméticos y fichas. Fichas propuestas = floor(sqrt(producción de esta partida / 10^9)); bonificación permanente de tasa ×(1+0,15×fichas gastadas), no duplica recursos previos. El objetivo final cuenta producción histórica y no ventas ni grano crudo. Se ofrece seguir jugando después de completarlo. No se obliga a prestigiar para finalizar.

## 7. Arquitectura técnica propuesta (Unity)
Unity 3D/URP, C#, Input System, TextMeshPro o UI Toolkit (uno por HUD), ScriptableObjects para datos, Unity Profiler para QA; Burst/Jobs o GPU instancing solo si perfilado justifica complejidad. Versiones y dependencias se fijan según instalación real; no instalar paquetes sin necesidad.
- Core: GameClock (tick fijo 10 Hz), ResourceLedger (transacciones, cantidades enteras exactas, conservación), EconomyService (costes, compras, contratos), ProgressionService (requisitos, zonas y prestigio). Separar de MonoBehaviours.
- World: FieldGrid (celdas, regeneración), ResourcePile (lotes por celda), MachineProcessor (input, buffer, output), LogisticsGraph (rutas y capacidades), RobotController (rutas visuales, simulación independiente). Transacciones atómicas y backpressure; no actualizar inventario desde animaciones.
- Player: FPSController, Interactor (raycast y capa de interacción), Inventory (dos tipos), ToolController, HandTool/RakeTool/VacuumTool/HeatTool. Consultas espaciales limitadas, evitar búsqueda global por frame. ToolDefinition para tasa, radio, ángulo, capacidad y efectos.
- Data: ResourceDefinition, UpgradeDefinition, ZoneDefinition, MachineDefinition, ContractDefinition, EconomyConfig; IDs estables, requisitos por ID, validación de referencias y valores no negativos. Balance editable sin recompilar.
- Visuals: PopcornVisualSystem (pool de objetos cercanos, representación instanciada por celdas, LOD, efectos de densidad), AudioFeedback, HUDPresenter. Máquinas publican eventos agregados; máximo inicial 300 rigidbodies cercanos activos y 2.000 instancias visibles por zona como punto de partida, ajustable por perfilado. Lejos: malla de montículo y animación de flujo. Nunca crear un GameObject por cada palomita histórica.
- Persistence: SaveService con versión de esquema, archivo temporal+reemplazo atómico, copia anterior, migraciones probadas. Guardar monedas, inventarios, cantidades de celdas, estado máquinas, compras, hitos, estadísticas, posición segura, semilla/temporizadores. Autosave cada 60 s y al salir; no escribir durante pruebas destructivas sin copia. Validar datos y recuperación de corrupción. Sin progreso offline en MVP; opción posterior con límite explícito.
- Aritmética: long con checked solo si rango probado; preferir BigInteger para contadores y economía avanzada, serializar como cadenas decimales invariantes; usar coma flotante únicamente para animación y tiempos, no para saldos. Acumular fracciones de tasa con residuo fijo. UI abrevia K/M/B/T/Q con tooltip del valor exacto y localización de escala numérica. Las conversiones de unidad se auditan (1 grano genera N palomitas, no N granos).

## 8. Plan de implementación por entregas (no ejecutado)
P0 Dirección: confirmar motor, versión, nombre y repositorio del código separado; proteger proyecto de Marte. Definir escenas, capas, nomenclatura y modelo económico.
P1 Vertical slice: escena de tres zonas, FPS, 20 plantas, inventarios, horno, depósito y tienda de bolsa. Criterio: recoger 60, transformar exactamente 60, vender 60, comprar bolsa de 40 y repetir sin pérdidas.
P2 Herramientas: rastrillo, aspiradora, feedback visible, límites de capacidad; campo y horno ampliables. Pruebas de alcance, colisiones, tasa y cambio de herramienta.
P3 Espectáculo: reactor térmico, propagación por celdas, efectos de pop, sonido y montículos; visuales desacoplados del balance.
P4 Automatización: robots, silos, cintas, rutas y backpressure. Criterio: 10 minutos sin intervención, contabilización exacta, atascos recuperables.
P5 Economía: contratos, variedades, sectores, escalado, prestigio, UI de cuello de botella. Simulación automatizada de tiempos y crecimiento; ajustar antes de congelar precios.
P6 Arte y sonido: modelos originales, mazorcas, herramientas, máquinas y robots de estilo caricaturesco; materiales optimizados; accesibilidad. No copiar assets de la referencia.
P7 Guardado y QA final: migraciones, cargas corruptas, pruebas de rendimiento y equilibrio, build PC. Persistencia básica debe existir desde P1 y reforzarse aquí.
Orden P1→P2→P3→P4→P5; arte puede trabajar en paralelo con contratos de assets y sin editar los mismos archivos. Sin autorizaciones de gasto ni créditos de Lovable.

## 9. Pruebas y criterios de aceptación
Unitarias: invariantes de recursos, compra sin fondos, requisitos, costes múltiples, conversión por variedad, desbordamiento numérico, contratos idempotentes, migración. Integración: producción bloqueada por tolva vacía/salida llena, robot sin ruta, cambio de sector, guardado durante procesamiento, carga y prestigio. Play: interacción desde primera persona, no atravesar suelo/objetos, efectos se detienen al soltar, sonido no satura, UI clara, flujo completo sin instrucciones externas. Balance: registrar tiempo a primera compra/aspiradora/robot/fábrica, monedas/s, proporción de espera, tiempo al objetivo. Rendimiento objetivo inicial PC 1080p 60 FPS (16,7 ms/frame), medir CPU/GPU y memoria con carga normal y estrés; no afirmar que se logra hasta medir. Comparar 1, 10 y 30 min, diferentes densidades; evitar GC por tick, fugas de pools y crecimiento ilimitado de objetos. QA conserva partidas reales y restaura copias antes de cerrar.
Criterio de salida del MVP: P1–P4 jugables, guardado funcional, 30 min sin bloqueo ni pérdida de recursos, evidencia y métricas reales, director valida. No confundir este GDD con implementación.

## 10. Coordinación de agentes
Seguir AGENTS.md de Game-Studio-Hub. Claude asigna Issues e IDs; roles sugeridos: A1 Core/economía/guardado, A2 jugador/herramientas, A3 arte/efectos/audio, A4 mundo/máquinas/logística, QA independiente. Cada tarea declara archivos propios, dependencias, aceptación y permisos; evitar escrituras simultáneas. No cambiar código de otro proyecto. Documentar objetivo, cambios, archivos, fallos reparados, pendientes, pruebas (ejecutadas o no), capturas reales, riesgos y commit. Responder al director con OK/PARCIAL/ERROR/BLOQUEADO + ID + enlace. Decisiones nuevas registradas y precios versionados. No inventar capturas, mediciones ni implementaciones. Claude valida antes de cerrar.

## 11. Decisiones pendientes
Confirmar motor, nombre comercial, repositorio del código, estilo visual definitivo, plataforma de lanzamiento y alcance de P1. Validar precios, escalado y tiempos con simulación y playtests; no están calibrados todavía. No aprobar gasto ni publicación comercial en este documento.
