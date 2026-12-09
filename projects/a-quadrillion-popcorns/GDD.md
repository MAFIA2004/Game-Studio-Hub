# A Quadrillion Popcorns — Game Design Document (GDD)
**Versión:** 0.8 · 2026-12-09 · Estado: propuesta de diseño, no implementada ni validada en Play.
**Nombre provisional:** A Quadrillion Popcorns. **Motor propuesto:** Unity 3D + C# (URP), sujeto a confirmación del director. PC, un jugador, primera persona, sin conexión. Referencia conceptual: Quadrillion Carrots; identidad, arte, código y nombres propios originales.
**Meta de campaña aprobada:** construir y abastecer el cine más grande del universo, entregando su pedido final de 10^15 palomitas (mil billones en español de escala larga). La producción histórica es una estadística, no una condición de victoria. No es necesario almacenar todas las palomitas simultáneamente.

## 1. Historia, identidad y gancho
El jugador hereda un puesto abandonado junto a un cine de pueblo que necesita 100 palomitas para su primera función. Cada pedido entregado aumenta la reputación, abre un destino y permite ampliar el negocio hasta construir el mayor cine del universo y abastecer su gran estreno. La historia se comunica mediante pedidos de clientes, mensajes cortos, camiones y cohetes de reparto y cambios visibles del cine. No requiere cinemáticas largas. El jugador trabaja para algo concreto, no únicamente para aumentar un contador.
**Promesa:** hacer reventar una montaña de granos, ver cómo se expande, aspirar una avalancha de palomitas y llenar un contenedor de pedido, enviarlo al cliente y ver cómo se abre el siguiente destino. Reinvertir el dinero permite alcanzar pedidos cada vez mayores. El volumen cambia visiblemente; el sonido y los efectos escalan sin saturar.
Pilares: interacción física directa; transformación espectacular; mejoras perceptibles; automatización progresiva; objetivos cortos y largos. No simulador agrícola realista, no esperas obligatorias largas, no microtransacciones ni monetización diseñada en esta fase.

## 2. Mundo y flujo espacial
Tres áreas contiguas, con rutas iniciales de 5–12 segundos a pie:
- Oeste: campo de 6×6 m (20 plantas de 12 granos de juego cada una), parcelas de expansión, almacén de mazorcas. Recogida directa al inventario de grano; sin minijuego de desgranar.
- Centro: plataforma de vertido, bandeja transparente de granos, máquina térmica inicial y cámara de expansión. El grano amarillo permanece visible en bandeja/silo hasta convertirse. Las palomitas blancas salen de la boquilla y caen a un recinto de recogida; paredes bajas evitan pérdidas. No se mezclan contadores de grano y palomitas.
- Este: muelle de expedición, contenedor transparente del pedido activo, buzón de pedidos, tienda y garaje de robots. El depósito acepta palomitas reales, las asigna al pedido activo hasta su cuota y paga por cada unidad entregada; el excedente se vende en una salida comercial separada. Más adelante las cintas y los robots llevan producto al muelle. El cine propio se construye visiblemente por módulos junto al complejo; los destinos externos se representan mediante tablero, vehículos y decorados, sin obligar a construir siete mapas completos.
Las plantas cosechadas se regeneran gratuitamente a los 12 s; cada parcela es finita, no hay campo infinito inicial. Se proponen mejoras de riego que reducen la regeneración a 9, 6 y 3 s, por 120, 900 y 8.000 monedas respectivamente, con niveles secuenciales y requisito de parcela mediana para el último. Parcelas, hornos, silos y pisos se abren físicamente; el jugador ve el crecimiento. Desbloqueo por sectores, nunca laberintos artificiales. La cámara de explosión permite lanzar una reacción manual segura de fantasía sin pretender representar procesos industriales reales.

## 3. Bucle y reglas de recursos
1. Mantener interacción sobre planta para recoger hasta 12 granos; planta se regenera a los 12 s (temporizador por planta, no por grano).
2. Transportar grano en bolsa (capacidad inicial 60), depositar manteniendo interacción en la tolva.
3. Encender máquina; consume grano de tolva y genera palomitas (1:1, salvo multiplicadores de variedad). Horno inicial procesa 10 granos/s. No consume recursos si salida está llena. Efectos de explosión representan producción confirmada, no la calculan.
4. Recoger del suelo con mano o herramienta; inventario de palomitas inicial 60, separado del grano. Depositar en el muelle: 1 moneda por palomita normal; el pedido activo avanza solo al entregar producto. El excedente va a venta libre sin contar en futuros pedidos.
5. Comprar mejoras con los ingresos parciales, expandir campo y automatizar. Al alcanzar la cuota se confirma el envío, se cobra una bonificación única y se abre el siguiente contrato. Construir el cine final con los módulos desbloqueados y abastecer su estreno.
El arranque incluye una máquina básica instalada, 20 plantas, una bolsa y 0 monedas. Primer lote de 60 se vende en ~30–60 s según interacción. Primera compra de 40 monedas inmediatamente accesible. Si hay bloqueo por capacidad, mostrar salida y permitir vaciar depósito; nunca destruir recursos por desbordamiento. Regeneración gratuita, imposible quedarse sin recursos de forma irreversible.

## 4. Controles, sensaciones y feedback
WASD movimiento, ratón mira, E interacción/vertido/venta, clic izquierdo herramienta, 1–4 ranuras, Tab tienda/inventario, Esc pausa. Reasignación de teclas y sensibilidad; FOV 70–100, opciones de desactivar sacudidas, destellos, vibración y blur; subtítulos si hay voz.
Mano: recoger planta o palomitas próximas. Rastrillo: barrer en arco visible hacia un punto. Aspiradora: cono desde la boquilla, estelas y partículas convergentes; nunca limpiar fuera del alcance mostrado. Cañón térmico: barrido de bandeja, convierte granos depositados, no crea ni destruye existencias. Reacción en cadena: pulsación carga y dispara un lote; propagación visual por celdas, conversión confirmada por simulación. Máquinas: mostrar progreso, capacidad, atasco y destino. Sonido personalizado mediante ElevenLabs Sound Effects, satisfactorio y con identidad propia; capas (pop individual al principio, grupos y textura continua después), límite de voces y volumen. Cumplir sección 14. HUD: monedas, dos inventarios con capacidad, acción contextual, producción/s, cliente activo, entregado/objetivo, porcentaje, recompensa y acceso al mapa de campaña. Contenedor transparente representa 0–100 % de avance con volumen normalizado, animación de carga y celebración de envío; no depende de simular cada unidad. Tienda muestra coste, efecto actual→nuevo, requisitos y retorno estimado.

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
Los módulos de sector incluyen ampliaciones de entrada/salida para evitar que una única cinta inicial limite permanentemente la producción. Los paquetes LOG1–LOG4, MOD1–MOD2 y M0–M6 de sección 13 son nuevas compras propuestas de v0.3; el precio de COSMIC incluye M0, no se cobra dos veces. Cada módulo tiene coste y capacidad configurables.
Fórmulas: coste del siguiente nivel n (n=0 inicial) = ceil(precio_base × 1,75^n); tasa del nivel n = tasa_base × 1,5^n; 10 niveles por módulo de etapa. Capacidades redondeadas a enteros. Compra múltiple calcula suma exacta, nunca solo precio final × cantidad. Cuello de botella de línea automatizada = mínimo de cosecha, transporte de grano, horno y transporte de salida convertido a la misma unidad, aplicando rendimiento de variedad. Monedas/s = palomitas vendidas/s × valor unitario.
Variedades: normal 1 palomita/grano, valor 1; dorada 5, valor 3; gigante 25, valor 10; cósmica 100, valor 50. El color, tamaño y rareza son legibles y tienen iconos; no dependen solo del color.
Los pedidos consumen palomitas del inventario o buffer de salida y acreditan su valor normal por cada entrega parcial, más una bonificación única al completar la cuota. No se exige una segunda entrega para cobrar, ni se acredita una misma unidad a varios pedidos. Los hitos de producción se conservan como estadísticas/logros sin pago en MVP para evitar inflación. Ver tabla de campaña en sección 6. Los pedidos no caducan ni penalizan al jugador por tardar. Se puede vender libremente mientras se amplía la planta; la cuota no retrocede.
Ejemplo línea inicial automatizada: 60 grano/s recolector, 150 cinta, 350 horno, 180 salida = 60 palomitas/s normales, hasta 60 monedas/s si no hay pausas. Tras mejorar cultivo y entrada, la salida puede limitar. UI identifica el cuello de botella.
**Metas de balance, no resultados medidos:** primera compra en 1–2 min; primera aspiradora en 5–10 min; primer robot en 15–25 min; circuito automático en 30–60 min; primera fábrica en 60–120 min. Ajustar por playtests. No esperar horas sin una decisión nueva.

## 6. Campaña: destinos, pedidos, construcción y final
**Objetivo aprobado:** construir y abastecer el cine más grande del universo. Cada destino principal se desbloquea al completar el anterior; un pedido visible en todo momento. Cantidades de destinos acordadas; bonificaciones, tiempos y requisitos son propuestas de balance, no resultados medidos.

| ID | Cliente / capítulo | Palomitas a entregar en ese pedido | Bonificación única (monedas) | Desbloqueo narrativo y de negocio |
|---|---|---:|---:|---|
| C01 | Cine de pueblo | 100 | 25 | multicines, primer módulo del cine propio |
| C02 | Multicines | 10.000 | 2.000 | parque de atracciones, logística y ampliaciones industriales |
| C03 | Parque de atracciones | 100.000 | 15.000 | estadio, reactor y ampliación de cine |
| C04 | Estadio gigantesco | 1.000.000 | 100.000 | ciudad futurista, maíz dorado y módulos de fábrica |
| C05 | Ciudad futurista | 100.000.000 | 5.000.000 | estación espacial, laboratorio y módulos gigantes |
| C06 | Estación espacial | 1.000.000.000.000 | 25.000.000.000 | gran estreno galáctico y módulo final del cine |
| C07 | Imperio galáctico / gran estreno del cine propio | 1.000.000.000.000.000 | 50.000.000.000.000 | final de campaña, celebración, juego libre |

La cuota de C07 es independiente de las anteriores; el total de campaña supera 10^15. Se entrega progresivamente y no se necesita almacenar la cuota entera. Todos los tipos de palomita son válidos en pedidos principales para evitar bloqueos. La producción, venta libre, entrega de pedidos y cantidad pendiente se muestran separadas. El primer contenedor de 100 se llena en dos viajes con bolsa de 60, o con una bolsa mejorada comprada con el primer ingreso. La bonificación se cobra automáticamente al completar, sin botón repetible. Los módulos visuales del cine se construyen automáticamente al concluir capítulos, incluidos en su recompensa; no requieren pagar una segunda vez. El último módulo debe quedar construido al cerrar C06; C07 solo termina con entrega completa. No hay temporizador obligatorio, deterioro de producto ni deuda.

**Ritmo y objetivos intermedios:** para evitar saltos de 100 millones a un billón, cada pedido a partir de C03 muestra hitos de expedición del 1 %, 5 %, 10 %, 25 %, 50 %, 75 % y 100 %, con animaciones de carga, insignias y desbloqueo escalonado de mejoras cuando proceda. No añaden cuotas, no consumen otra vez ni pagan monedas extra en MVP. Entre hitos la tienda propone la mejora de mayor impacto sobre el cuello de botella y muestra progreso aproximado en minutos a ritmo actual. No prometer tiempos de campaña hasta simular la economía.

**Reglas de acceso:** las compras base de sección 5 mantienen sus precios y requisitos de equipo; añadir requisito C01 completado para SILO1, BOT1, BELT1; C02 para OVEN2, BOT2, FIELD2, BELT2, CHAIN1; C03 para FACT1; C04 para GOLD y LAB1; C05 para COSMIC. Herramientas manuales, riego y mejoras de capacidad accesibles antes. Los hitos intermedios nunca bloquean maquinaria imprescindible para terminar el pedido actual. A partir de C05, megamódulos escalables disponibles antes de la cuota final: comprobar mediante simulación que la tasa accesible permite cerrar cada capítulo sin espera excesiva. Si no, adelantar escalones y ajustar costes. No bloquear un medio de producción detrás del pedido que lo necesita.

**Escalada:** cada sector avanzado tiene escalones de volumen abstracto; multiplicador de capacidad ×10 por escalón, coste provisional ceil(25.000.000 × 15^k), k=0..9. Se habilitan por poder adquisitivo y hitos del capítulo activo, no por completar ese mismo capítulo. Para v0.3, aplicar exactamente la escalera de sección 13: M0–M3 en C06, M4–M6 en C07. Los escalones M7–M9 quedan reservados para juego libre. Aplicar multiplicador coordinado a campo, transporte, horno y salida; los lotes representan grandes cantidades. Simular ingresos parciales, reinversión y coste total de módulos antes de fijar el balance. Objetivo revisado: 4–6 h para una primera campaña, con referencia del escenario económico de sección 13. No es una duración verificada en el juego. Mantener destinos y cuotas aprobados, ajustar tasas y precios tras playtests.

Prestigio opcional reservado para después del final de campaña para no borrar pedidos y confundir la historia. Fórmula preliminar de fichas = floor(sqrt(producción de esta partida / 10^9)); bonificación de tasa ×(1+0,15×fichas gastadas). Conservar récords, cine completado y cosméticos; confirmar reinicio de economía y abrir una nueva campaña con identificador distinto. Puede seguir jugando indefinidamente sin prestigiar.

## 7. Arquitectura técnica propuesta (Unity)
Unity 3D/URP, C#, Input System, TextMeshPro o UI Toolkit (uno por HUD), ScriptableObjects para datos, Unity Profiler para QA; Burst/Jobs o GPU instancing solo si perfilado justifica complejidad. Versiones y dependencias se fijan según instalación real; no instalar paquetes sin necesidad.
- Core: GameClock (tick fijo 10 Hz), ResourceLedger (transacciones, cantidades enteras exactas, conservación), EconomyService (costes y compras), OrderService (entrega parcial, liquidación, excedente y recompensa atómica), CampaignService (secuencia, hitos, destino, módulos del cine y final), ProgressionService (requisitos, zonas y prestigio). Separar de MonoBehaviours.
- World: FieldGrid (celdas, regeneración), ResourcePile (lotes por celda), MachineProcessor (input, buffer, output), LogisticsGraph (rutas y capacidades), DispatchDock (buffer, pedido activo y salida comercial con excedente), TheaterBuilder (módulos visuales por capítulo), RobotController (rutas visuales, simulación independiente). Transacciones atómicas y backpressure; no actualizar inventario desde animaciones.
- Player: FPSController, Interactor (raycast y capa de interacción), Inventory (dos tipos), ToolController, HandTool/RakeTool/VacuumTool/HeatTool. Consultas espaciales limitadas, evitar búsqueda global por frame. ToolDefinition para tasa, radio, ángulo, capacidad y efectos.
- Data: ResourceDefinition, UpgradeDefinition, ZoneDefinition, MachineDefinition, ContractDefinition (ID, cliente, cuota BigInteger, bonus, dependencias, hitos), TheaterModuleDefinition, EconomyConfig; IDs estables, requisitos por ID, validación de referencias y valores no negativos. Balance editable sin recompilar.
- Visuals: PopcornVisualSystem (pool de objetos cercanos, representación instanciada por celdas, LOD, efectos de densidad), AudioFeedback, HUDPresenter, OrderContainerPresenter (llenado normalizado, estado y animación de expedición). Máquinas publican eventos agregados; máximo inicial 300 rigidbodies cercanos activos y 2.000 instancias visibles por zona como punto de partida, ajustable por perfilado. Lejos: malla de montículo y animación de flujo. Nunca crear un GameObject por cada palomita histórica.
- Persistence: SaveService con versión de esquema, archivo temporal+reemplazo atómico, copia anterior, migraciones probadas. Guardar monedas, inventarios, cantidades de celdas, estado máquinas, compras, ID de campaña, pedido activo, cantidades entregadas por pedido, bonificaciones cobradas, hitos, módulos del cine, estado final, estadísticas, posición segura, semilla/temporizadores. Autosave cada 60 s y al salir; no escribir durante pruebas destructivas sin copia. Validar datos y recuperación de corrupción. Sin progreso offline en MVP; opción posterior con límite explícito.
- Aritmética: long con checked solo si rango probado; preferir BigInteger para contadores y economía avanzada, serializar como cadenas decimales invariantes; usar coma flotante únicamente para animación y tiempos, no para saldos. Acumular fracciones de tasa con residuo fijo. UI abrevia K/M/B/T/Q con tooltip del valor exacto y localización de escala numérica. Las conversiones de unidad se auditan (1 grano genera N palomitas, no N granos).

## 8. Plan de implementación por entregas (no ejecutado)
P0 Dirección: confirmar motor, versión, nombre y repositorio del código separado; proteger proyecto de Marte. Definir escenas, capas, nomenclatura y modelo económico.
P1 Vertical slice: escena de tres zonas, FPS, 20 plantas, inventarios, horno, depósito transparente, pedido C01, recompensa y tienda de bolsa. Criterio: entregar 60 y cobrar 60, comprar bolsa de 40, entregar las 40 restantes, cobrar 40 + 25 de bonus, mostrar cine ampliado y desbloquear C02; saldo final 85 si no hay otras compras. Reiniciar/cargar a mitad y al completar sin duplicaciones.
P2 Herramientas: rastrillo, aspiradora, feedback visible, límites de capacidad; campo y horno ampliables. Pruebas de alcance, colisiones, tasa y cambio de herramienta.
P3 Espectáculo: reactor térmico, propagación por celdas, efectos de pop, sonido y montículos; visuales desacoplados del balance.
P4 Automatización: robots, silos, cintas, rutas y backpressure. Criterio: 10 minutos sin intervención, contabilización exacta, atascos recuperables.
P5 Economía y campaña: siete destinos, hitos intermedios, módulos visibles del cine, final de estreno, variedades, sectores, escalado, prestigio postfinal, UI de cuello de botella. Simulación automatizada de tiempos y crecimiento; ajustar antes de congelar precios.
P6 Arte y sonido: modelos originales, mazorcas, herramientas, máquinas y robots de estilo caricaturesco; materiales optimizados; accesibilidad. No copiar assets de la referencia. Aplicar dirección sonora de sección 14 desde P1 y sustituir placeholders antes del cierre de cada mecánica; revisión multiagente obligatoria de sección 15 en todas las entregas jugables.
P7 Guardado y QA final: migraciones, cargas corruptas, pruebas de rendimiento y equilibrio, build PC. Persistencia básica debe existir desde P1 y reforzarse aquí.
Orden P1→P2→P3→P4→P5; arte puede trabajar en paralelo con contratos de assets y sin editar los mismos archivos. Sin autorizaciones de gasto ni créditos de Lovable.

## 9. Pruebas y criterios de aceptación
Unitarias: invariantes de recursos, compra sin fondos, requisitos, costes múltiples, conversión por variedad, desbordamiento numérico, contratos idempotentes, migración, entrega parcial/excedente, desbloqueo secuencial, final condicionado a C07, conservación de cantidad, pago atómico. Integración: producción bloqueada por tolva vacía/salida llena, robot sin ruta, cambio de sector, guardado durante procesamiento, carga y prestigio, guardado justo antes/después del último envío, fallo de animación sin pérdida de recursos, venta libre sin avance de pedido. Play: interacción desde primera persona, no atravesar suelo/objetos, efectos se detienen al soltar, sonido no satura, UI clara, flujo completo sin instrucciones externas. Balance: registrar tiempo a primera compra/aspiradora/robot/fábrica, monedas/s, proporción de espera, tiempo por capítulo y al objetivo; validar que cada capítulo se alcanza sin bloqueos de acceso ni esperas excesivas. Rendimiento objetivo inicial PC 1080p 60 FPS (16,7 ms/frame), medir CPU/GPU y memoria con carga normal y estrés; no afirmar que se logra hasta medir. Comparar 1, 10 y 30 min, diferentes densidades; evitar GC por tick, fugas de pools y crecimiento ilimitado de objetos. QA conserva partidas reales y restaura copias antes de cerrar.
Criterio de salida del MVP: P1–P4 jugables, C01→C02 funcional, guardado funcional, 30 min sin bloqueo ni pérdida de recursos, evidencia y métricas reales, director valida. No confundir este GDD con implementación.

## 10. Coordinación de agentes
Seguir AGENTS.md de Game-Studio-Hub. Claude asigna Issues e IDs; roles sugeridos: A1 Core/economía/guardado, A2 jugador/herramientas, A3 arte/efectos/audio, A4 mundo/máquinas/logística, QA independiente. Cada tarea declara archivos propios, dependencias, aceptación y permisos; evitar escrituras simultáneas. No cambiar código de otro proyecto. Documentar objetivo, cambios, archivos, fallos reparados, pendientes, pruebas (ejecutadas o no), capturas reales, riesgos y commit. Responder al director con OK/PARCIAL/ERROR/BLOQUEADO + ID + enlace. Decisiones nuevas registradas y precios versionados. No inventar capturas, mediciones ni implementaciones. Claude valida antes de cerrar. Para este proyecto son obligatorios los roles independientes, ciclo de crítica, mejora, QA funcional y prueba como jugador de sección 15. Todos los agentes, sin excepción, deben mantener informes detallados de avance y cierre según sección 16; Claude verifica el informe y el relevo antes de cerrar una tarea.

## 11. Decisiones pendientes
Confirmar motor, nombre comercial, repositorio del código, estilo visual definitivo, plataforma de lanzamiento y alcance de P1. Validar precios, bonificaciones, requisitos de compras, escalado, mejoras de riego y tiempos con simulación detallada y playtests; el escenario agregado de sección 13 ya fue calculado, pero no sustituye el balance del juego real. Los siete destinos, el propósito de construir/abastecer el cine y el pedido final de 10^15 quedan aprobados por el propietario el 2026-12-09. Los demás detalles nuevos son propuestas de diseño. No aprobar gasto ni publicación comercial en este documento.

## 12. Registro de cambios
- v0.2 (2026-12-09): objetivo de cine galáctico aprobado; campaña de pedidos reales en lugar de hitos de producción como condición final, entrega parcial remunerada, contenedor visual, expansión del cine, hitos intermedios, regeneración mejorable, cambios de economía, arquitectura, persistencia y QA. Documento actualizado; sin código, pruebas de Play ni simulación de balance ejecutadas.

- v0.3 (2026-12-09): planificación cuantitativa de campaña delegada por el propietario. Se calculó un escenario agregado de compras e ingresos, se adelantaron los desbloqueos espaciales y se propusieron paquetes logísticos coordinados. No se ejecutó Unity ni se modificó código del juego.

- v0.4 (2026-12-09): ElevenLabs aprobado como proveedor de efectos personalizados; estándar sonoro y protocolo obligatorio de máxima calidad, crítica independiente, mejora, QA funcional y prueba crítica de jugador. Sin generar audio, gastar créditos, ejecutar Unity ni modificar código.

- v0.5 (2026-12-09): informes detallados obligatorios de inicio, avance, cierre y relevo para cada agente; formato, rutas propuestas e índice de coordinación. Sin modificar código ni ejecutar agentes de desarrollo.

## 13. Plan de ritmo y balance v0.3
### 13.1 Regla de campaña
Una sola partida continua, sin reiniciar dinero, herramientas, terrenos, máquinas ni inventario entre destinos. Solo cambia el pedido activo. El jugador comienza con una meta de 100 y recibe nuevos objetivos automáticamente tras cada entrega completa; el cine se amplía por módulos. Las cantidades de sección 6 se conservan. No dividir el juego en siete mapas ni exigir viajar a otro mapa para entregar. El contador del pedido actual empieza en cero, pero se conservan las estadísticas históricas. Mostrar desde el principio próximo desbloqueo y mejora útil.

### 13.2 Resultado del modelo de balance
Escenario determinista de referencia ejecutado el 2026-12-09: compras secuenciales según fondos y requisitos de entrega, ingresos parciales, bonificaciones al terminar y tasas efectivas supuestas (no medidas). Saldos y unidades enteros exactos con BigInt; tiempos calculados como unidades/tasa. No simula recorrido, animaciones, cultivo individual, colas de máquinas, elección libre, pausas, latencia ni errores. Se han comprobado asequibilidad de las compras de esta ruta y continuidad de ingresos, NO el rendimiento de una implementación. La primera versión con hitos M1=1%, M2=10%, M3=50% en C06 arrojó ~392 min solo para la estación espacial; se descarta por esperas prolongadas.

| Destino | Pedido | Minutos de referencia | Ritmo de primera partida al 55–70% de tasa | Tasa efectiva final supuesta (palomitas/s) |
|---|---:|---:|---:|---:|
| C01 Cine de pueblo | 100 | 0,94 | 1,3–1,7 min | 2 |
| C02 Multicines | 10.000 | 13,30 | 19–24 min | 30 |
| C03 Parque | 100.000 | 25,86 | 37–47 min | 120 |
| C04 Estadio | 1.000.000 | 21,32 | 30–39 min | 1.800 |
| C05 Ciudad | 100.000.000 | 17,66 | 25–32 min | 100.000 |
| C06 Estación espacial | 1.000.000.000.000 | 61,67 | 88–112 min | 1.000.000.000 |
| C07 Estreno galáctico | 1.000.000.000.000.000 | 46,67 | 67–85 min | 1.000.000.000.000 |
| TOTAL | 1.001.000.101.110.100 | 187,42 (3,12 h) | 4,46–5,68 h | — |

La sensibilidad 55–70% supone que todas las tasas efectivas se reducen proporcionalmente, sin modificar costes ni decisiones. Es un escenario ilustrativo, no predicción de retención ni garantía de 4–6 h. La tasa final astronómica representa unidades lógicas agregadas, jamás objetos físicos.

### 13.3 Compras adicionales y cuellos de botella
Precios en monedas del juego, propuestos. Estos paquetes amplían coordinadamente campo, robots/cintas, buffer y salida; no multiplican el valor de cada unidad ni sustituyen los requisitos de herramientas anteriores. Las capacidades de diseño deben igualar o superar la tasa final de referencia de la línea según variedad y pérdidas medidas. Para automatización, capacidad nominal de grano >= ceil(tasa de palomitas/rendimiento) y capacidad de salida >= tasa de palomitas. Dimensionar buffers para al menos 2 s de tasa nominal, con contabilidad agregada y backpressure.

| ID | Disponible | Coste | Tasa efectiva de referencia después de compra | Requisito adicional |
|---|---|---:|---:|---|
| LOG1 | C03 | 12.000 | 120 normales/s | FIELD2, BELT2 |
| LOG2 | C04 | 30.000 | 350 normales/s | FACT1, LOG1 |
| LOG3 | C04 | 90.000 | 850 normales/s | LOG2 |
| LOG4 | C04 | 180.000 | 1.800 normales/s | LOG3 |
| MOD1 | C05 | 5.000.000 | 50.000 gigantes/s | LAB1, LOG4 |
| MOD2 | C05 | 15.000.000 | 100.000 gigantes/s | MOD1 |
| COSMIC/M0 | C06 | 25.000.000 | 1.000.000 cósmicas/s | COSMIC incluye línea inicial; MOD2, LAB1 |
| M1 | C06, 0,1% del pedido | 375.000.000 | 10.000.000/s | M0 |
| M2 | C06, 1% | 5.625.000.000 | 100.000.000/s | M1 |
| M3 | C06, 10% | 84.375.000.000 | 1.000.000.000/s | M2 |
| M4 | C07, inicio | 1.265.625.000.000 | 10.000.000.000/s | M3 |
| M5 | C07, 1% | 18.984.375.000.000 | 100.000.000.000/s | M4 |
| M6 | C07, 10% | 284.765.625.000.000 | 1.000.000.000.000/s | M5 |

GOLD conserva precio 150.000; con LOG4, la variedad dorada permite 9.000 palomitas/s (1.800 granos/s ×5), salida ampliada como parte de GOLD. LAB1 conserva precio 1.500.000 e incluye línea de 25.000 gigantes/s (1.000 granos/s ×25). MOD1/MOD2 suben la tasa efectiva y su capacidad de salida. M0–M6 conservan fórmula de precios de sección 6. Su tasa nominal de grano es al menos 1/100 de su tasa de palomitas (cósmico). El jugador puede automatizar órdenes; las compras requieren decisión, no se cobran solas.
C06 incluye indicadores de 0,1%, 1% y 10% además de los hitos estándar; C07 usa 1% y 10%. No exigir 100% para abrir una mejora necesaria para alcanzarlo.

### 13.4 Ruta reproducible del cálculo
La lista es una ruta posible, no obliga al jugador a comprar en este orden. Todas las compras se realizan al alcanzar el mayor de (unidades requeridas por hito, unidades para pagar el coste). Los IDs sin hito explícito tienen mínimo 0. La tasa es de palomitas efectivamente entregadas por segundo, incluye interacción manual implícita. Grano y palomita se distinguen. Antes de BOT2, el jugador sigue recogiendo y entregando a mano; BOT1 automatiza cosecha, no venta.

| Capítulo | Tasa inicial | Secuencia de compra → tasa posterior |
|---|---:|---|
| C01 | 1,5 | BAG1 a 40 entregadas → 2 |
| C02 | 2 | RAK1→3; FIELD1→4; OVEN1→6; VAC1→9; BAG2→13; SILO1→13; BOT1→20; BELT1→30 |
| C03 | 30 | OVEN2→45; BOT2→60; FIELD2→60; BELT2→60; HEAT1→60; CHAIN1→60; LOG1→120 |
| C04 | 120 | FACT1→120; LOG2→350; LOG3→850; LOG4→1.800 |
| C05 | 1.800 | GOLD→9.000; LAB1→25.000; MOD1→50.000; MOD2→100.000 |
| C06 | 100.000 | COSMIC/M0→1.000.000; M1→10.000.000; M2→100.000.000; M3→1.000.000.000 |
| C07 | 1.000.000.000 | M4→10.000.000.000; M5→100.000.000.000; M6→1.000.000.000.000 |

Algoritmo reproducible: iniciar saldo 0 y tiempo 0; por capítulo, entregado=0; para cada compra de la ruta, calcular delta=max(0, hito-entregado, ceil(max(0,coste-saldo)/valor por unidad)). Si entregado+delta supera cuota, ruta inválida. Añadir delta/tasa al tiempo, delta al entregado y delta×valor-coste al saldo; aplicar nueva tasa y, si cambia variedad, valor nuevo a entregas futuras. Completar la cuota restante, sumar bonus del capítulo, conservar saldo y tasa. Se parte con valor 1; tras GOLD valor 3, LAB1 valor 10, COSMIC valor 50. No se usa venta libre ni ingresos de retos. Saldos al cierre de C01–C05: 85; 3.255; 37.955; 777.955; 982.093.181. Al cierre de C06: 49.935.582.093.181; C07: 49.794.919.957.093.181. Son resultados del escenario, no precios definitivos.

### 13.5 Evitar aburrimiento y trabajo repetitivo
- Primer minuto: recoger, explotar, entregar, comprar bolsa y abrir el segundo cliente; tutorial integrado, sin muro de texto.
- Primeros 15–25 min: aspiradora y robot; enseñar crecimiento sin largas caminatas. La recogida manual deja de ser obligatoria conforme aparece la automatización.
- Capítulos C03–C05: construir y ampliar físicamente la línea; objetivos sugeridos por el cuello de botella; recordar que no hay que comprar todo para avanzar.
- C06–C07: la ruta de referencia tiene 15–17 min activos entre grandes escalones. Añadir objetivos opcionales cada 2–5 min (optimizar una línea, activar una ráfaga visual, personalizar un módulo del cine, preparar expedición); no bloquear producción, no imponer tareas repetitivas, no añadir ingresos al modelo base hasta balancearlos. Si una prueba muestra más de 5 min sin decisión interesante, ofrecer mejoras intermedias útiles y volver a simular.
- Victoria: animación de gran estreno, estadísticas y acceso a juego libre; conservar todo si no se elige prestigio.

### 13.6 Validación pendiente y entregables
A1/Core: implementar simulador de economía reproducible y pruebas de rutas alternativas, verificar capacidad real de cada cuello de botella, fondos y ausencia de bloqueos. A2 y A4: cronometrar recorrido/cosecha/entrega, y calibrar tasas efectivas con 3 playtests; A3: que la escala sea perceptible sin afectar la tasa. QA: probar sin compras óptimas, guardar/cargar en cambio de pedido, verificar que no hay duplicación ni pérdida, y documentar minutos por etapa. Director aprueba cambios de balance tras evidencias. Este plan no implementa el juego ni asegura que la duración real coincida con el modelo.

## 14. Dirección sonora obligatoria
**Proveedor aprobado: ElevenLabs Sound Effects** para crear efectos de sonido personalizados. Objetivo: sonido satisfactorio, llamativo, memorable y con identidad propia, sincronizado con acciones y escala visual. No aceptar pitidos genéricos, ruido procedural básico ni efectos de stock genéricos como resultado final; los placeholders deben estar identificados y reemplazarse antes de aprobar cada mecánica. No ejecutar generación de audio en tiempo de juego: usar clips locales. La elección de ElevenLabs no autoriza gastar créditos ni contratar planes; verificar licencia comercial y autorización antes de generar o distribuir assets definitivos.

| Evento | Diseño sonoro requerido |
|---|---|
| Cosechar y verter maíz | Crujido de tallo, hojas, cascada de granos y golpe granular al recipiente |
| Palomita individual | Pop crujiente, con cuerpo y remate breve, agradable al repetirse |
| Reacción masiva | Oleadas de pops, crescendo y remate espectacular, sin saturación |
| Rastrillo | Roce y arrastre granular sincronizado con el contacto |
| Aspiradora | Arranque, motor/succión en bucle, recogida modulada por caudal, aviso de llenado y parada limpia |
| Horno y cañón térmico | Carga, activación, conversión, bucle y parada diferenciados |
| Robots, cintas y fábrica | Servos, motores y rodillos con carácter y variación por escala y distancia |
| UI, compras y mejoras | Confirmaciones cortas, distintivas, satisfactorias; errores diferenciables |
| Pedidos y estreno | Llenado, cierre, expedición, hitos y celebración final exclusiva |

A3 debe crear un catálogo de eventos, generar candidatos específicos cuando exista autorización, seleccionar por escucha comparativa en contexto, preparar entre 4 y 8 variantes iniciales de efectos repetitivos, recortar silencios, evitar clipping y clics, preparar bucles sin cortes perceptibles y guardar maestros WAV con registro de origen, licencia, fecha y versión. Variar selección, tono y volumen sutilmente sin perder identidad. Mezclar con AudioMixer (SFX, UI, maquinaria, ambiente, música; controles independientes), espacialización 3D para fuentes del mundo, prioridades, pooling y límites de voces; agrupar eventos masivos por densidad en vez de reproducir un clip por palomita. El crecimiento debe percibirse por capas, ritmo y textura, no solo volumen. QA escucha con auriculares y altavoces a distintos niveles, verifica sincronización, ausencia de saturación y fatiga tras 10–15 min de uso repetido, transiciones y parada inmediata de bucles al cambiar herramienta, pausar o salir. El crítico evalúa identidad, placer, claridad y repetición y exige iteración si suena genérico. No marcar el audio como aprobado sin evidencia de escucha real.

## 15. Estándar de máxima calidad y revisión multiagente
**Mandato del director:** perseguir la máxima calidad de un juego comercial pulido dentro del alcance aprobado. No confundir funcional con terminado; priorizar diversión, sensación de control, impacto audiovisual, claridad, progresión, accesibilidad, estabilidad y rendimiento. No copiar assets ni sacrificar el juego existente. No ampliar alcance, gastar créditos ni introducir dependencias de pago sin permiso. Los agentes deben cuestionar sus propios resultados y buscar mejoras concretas, no aprobar por cortesía.

### 15.1 Responsabilidades independientes
- Claude/coordinador: asigna tareas, archivos y criterios verificables, controla dependencias y evita escrituras simultáneas; decide qué mejoras delegar dentro del alcance y eleva cambios de visión al director.
- Implementador (A1–A4 según especialidad): desarrolla, ejecuta sus pruebas básicas, entrega commit y evidencia; no puede darse a sí mismo la aprobación final.
- Crítico de diseño y calidad (C1, distinto del autor): revisa el resultado, compara con el objetivo de calidad y detecta mecánicas aburridas, feedback débil, modelos genéricos, mala UI, sonidos pobres, ritmo o incoherencias. Emite hallazgos accionables y priorizados; no modifica archivos durante la revisión.
- Agente de mejora (M1 u otro especialista distinto del crítico): recibe hallazgos, corrige y pule de forma incremental, preserva lo que funciona, entrega cambios trazables y solicita nueva revisión.
- QA funcional (Q1 independiente): prueba el juego real en Unity Play o build, verifica controles, mecánicas, guardado/carga, economía, colisiones, regresiones, rendimiento y casos límite; reproduce fallos y aporta evidencia. No sustituir Play por inspección de código.
- Jugador crítico (Q2, independiente de Q1 y de los autores): juega como usuario nuevo sin instrucciones internas, evalúa los primeros minutos, claridad del objetivo, satisfacción, respuesta audiovisual, repetición, decisiones, ritmo de mejoras y ganas de seguir jugando. Señala momentos exactos de confusión o aburrimiento y propone mejoras. No basta con comprobar que no hay bugs.

### 15.2 Ciclo obligatorio por entrega jugable
1. Implementación con criterios de aceptación definidos antes de tocar código.
2. Pruebas básicas del autor y congelación de cambios para evaluación.
3. Crítica C1 y sesiones de Q1/Q2 independientes; si comparten una instancia de Unity, turnos exclusivos y backups, sin edición simultánea ni alteración de partidas reales.
4. Consolidar hallazgos con ID, gravedad, escena/versión, reproducción, impacto, evidencia y dueño; M1/especialista corrige los aceptados. Los cambios mayores de diseño requieren decisión del director.
5. Q1 vuelve a probar correcciones y regresiones; C1 y Q2 reevalúan calidad y experiencia afectadas. Repetir hasta satisfacer criterios o declarar explícitamente bloqueo, discrepancia o deuda aceptada por el director.
6. Claude valida y registra commit, pruebas reales, resultados, limitaciones y decisión de cierre. No afirmar que se jugó, escuchó o midió si no ocurrió. Si faltan agentes o acceso a Unity, registrar BLOQUEADO/PARCIAL; no simular independencia ni inventar evidencia.

### 15.3 Puerta de calidad y entregables
Evaluar por separado jugabilidad/diversión, sensaciones de herramientas, identidad visual, audio, UI/UX, progresión y balance, rendimiento y estabilidad. Propuesta inicial: valoración razonada 1–5 por dimensión (4/5 mínimo para cierre de entrega, nunca promediar para ocultar una dimensión deficiente); no es una medición objetiva ni sustituye criterios funcionales. Cero bloqueos críticos, pérdida de partida o fallos graves abiertos; defectos menores registrados con responsable y aceptación explícita si se posponen. Medir el objetivo de rendimiento de sección 9 con Profiler, no garantizarlo sin medición. Capturas reales antes/después y clips breves cuando sea posible, logs y tiempos de prueba en el repositorio del proyecto; proteger datos de partidas. Para Q2, registrar al menos una sesión inicial y sesiones sobre cada nueva mecánica o capítulo accesible, con observaciones y decisiones. Antes de publicación, repetir prueba de campaña completa y buscar validación humana del director; una crítica de IA no equivale a estudio de usuarios humanos. No prolongar indefinidamente una ronda sin progreso: si tras dos iteraciones no se resuelve un problema, elevar alternativas al coordinador/director y dejar el estado abierto.

## 16. Informes obligatorios de agentes y continuidad de trabajo
**Instrucción para Claude y todos sus subagentes, incluidos implementadores, críticos, agentes de mejora, QA y jugador crítico:** cada agente debe mantener un resumen escrito, detallado y actualizado de lo que está haciendo y entregar un informe de cierre al terminar su tarea, incluso si el resultado es parcial, fallido o bloqueado. No se considera una tarea entregada por el mero hecho de modificar archivos o enviar un mensaje de OK. El coordinador debe verificar que existe el informe y que permite continuar el trabajo sin releer el proyecto completo ni repetir pruebas innecesariamente.

### 16.1 Cuándo y dónde informar
- Al iniciar: identificar tarea, objetivo, alcance autorizado, estado de partida, dependencias, archivos reservados y criterios de aceptación.
- Durante el trabajo: actualizar al completar un hito significativo, cambiar de enfoque, descubrir un problema, entregar un relevo o interrumpir la sesión. Indicar qué está en curso y qué falta; no esperar al cierre para comunicar un bloqueo. Evitar actualizaciones vacías o repetitivas.
- Al terminar: actualizar el informe con el resultado definitivo, pruebas, evidencia, limitaciones y siguiente paso. Distinguir claramente cambios realizados, propuestas no ejecutadas y pruebas pendientes.
- Guardar los informes en el repositorio del proyecto, en `Docs/agentes/<ID-tarea>/<ID-agente>.md` (ruta propuesta, respetar las convenciones reales del repositorio de código cuando se confirme). Un archivo por agente y tarea, actualizado en lugar de duplicado; enlazarlo desde la Issue asignada y el registro de entregas. Si todavía no existe repositorio de código, usar `projects/a-quadrillion-popcorns/agents/<ID-tarea>/<ID-agente>.md` en Game-Studio-Hub. No crear informes ficticios ni escribir en el proyecto de Marte.
- El coordinador mantiene un índice breve de tareas activas, terminadas, bloqueadas y pendientes, con propietario, estado, último cambio y enlace al informe. Cada agente lee primero su tarea, el índice y los informes relevantes; consultar código y GDD por secciones según necesidad. Los informes no sustituyen la verificación del código fuente ni la revisión independiente.

### 16.2 Formato mínimo de cada informe
1. **Identificación:** ID de tarea, agente y rol, fecha/hora, fase, rama y commit base; estado (EN CURSO, OK, PARCIAL, ERROR o BLOQUEADO).
2. **Objetivo y alcance:** qué se le pidió, criterios de aceptación y límites; cambios de enfoque y motivos.
3. **Trabajo realizado:** descripción concreta de cada implementación, modificación, eliminación, revisión o prueba; qué había antes, qué hay ahora y por qué.
4. **Archivos y componentes afectados:** rutas exactas, clases, escenas, prefabs, assets o ajustes relevantes; commits y enlaces verificables. Indicar explícitamente si no se modificaron archivos.
5. **Pruebas y evidencias:** procedimiento, entorno, resultado por criterio, métricas reales, capturas/logs/clips cuando procedan; distinguir pruebas ejecutadas de las no ejecutadas y su motivo.
6. **Hallazgos, errores y decisiones:** problemas detectados, corregidos o pendientes, gravedad, impacto, riesgos, alternativas y justificación. Críticos y QA incluyen pasos de reproducción y referencias; jugador crítico incluye momentos concretos de confusión, satisfacción o aburrimiento.
7. **Estado actual y relevo:** qué está funcionando, qué está haciendo en este momento si sigue abierto, qué falta, dependencias o permisos, siguiente acción concreta, agente responsable y archivos que debe consultar. Identificar regresiones posibles y cómo comprobarlas. No declarar terminado si quedan criterios obligatorios sin validar.
8. **Resumen ejecutivo:** síntesis breve de cambios, resultados y pendientes para que Claude y el director comprendan el avance rápidamente, enlazando las evidencias y el detalle anterior.

Claude debe comprobar coherencia entre informe, commit y evidencias antes de cerrar o reasignar. Los agentes revisores no deben aprobar su propio trabajo; las críticas y correcciones conservan trazabilidad mediante IDs. No exponer credenciales ni datos de partidas personales. Si no hay acceso de escritura o pruebas, informar la limitación real, conservar el estado pendiente y no fingir que el informe o las pruebas se guardaron.

## 17. Dirección artística obligatoria y producción 3D
Referencia visual principal aprobada: Quadrillion Carrots. Igualar su lenguaje visual y nivel de acabado, con assets originales: 3D estilizado, formas redondeadas, proporciones caricaturescas, colores vivos, materiales limpios, iluminación suave, sombras coherentes, detalle cuidado incluso en tornillos, uniones, botones, cables, vegetación y animaciones. No aceptar modelos genéricos, texturas borrosas, geometría defectuosa ni placeholders como arte final.
Referencias para estudiar capturas, tráiler y gameplay:
- [Steam: capturas y tráiler](https://store.steampowered.com/app/5152560/Quadrillion_Carrots/)
- [Galería de imágenes](https://ggfeed.org/games/quadrillion-carrots/)
- [Gameplay](https://www.youtube.com/watch?v=p46kR7CI6Dk)
Claude debe comprobar estos enlaces y construir un tablero con numerosas referencias anotadas de entorno, vegetación, herramientas FPS, maquinaria, UI, iluminación y materiales, con procedencia y timestamps; no reutilizar assets ajenos. Las imágenes individuales todavía no están incorporadas.
Pipeline: agente de concepto genera imágenes originales de cada asset, vistas frontal/lateral/trasera y tres cuartos coherentes, fondo neutro, escala y paleta aprobadas. Agente 3D convierte imágenes en modelos texturizados mediante Tencent Hunyuan 3D Studio, proveedor confirmado por el director: https://3d.hunyuan.tencent.com/studio/creation/model/high (acceso y cuotas por verificar), revisa malla, UV, texturas, normales, pivotes, escala, piezas móviles separadas, colisiones y LOD; exporta GLB/FBX según compatibilidad real y prepara prefabs Unity. Agente de integración ajusta materiales URP, iluminación, animación y rendimiento. Crítico visual independiente compara capturas reales con referencias y devuelve defectos concretos; otro agente pule y QA verifica en Play. Claude distribuye tareas y dependencias. Presupuesto comunicado: cinco créditos diarios por cuenta, presupuesto inicial nominal de 15 diarios (tres cuentas), posible ampliación futura a 30 sujeto a disponibilidad, autorización y condiciones del proveedor; no asumir acceso ni eludir límites. Priorizar assets reutilizables y aprobar conceptos antes de gastar créditos. No generar ni comprar sin autorización aplicable.

## 18. Gestión preventiva del contexto y continuidad (obligatoria)
Claude debe considerar que los chats normales de ChatGPT tienen contexto finito y no necesariamente exponen su consumo exacto. Nunca asignar una fase entera a un chat sin dividirla en tareas pequeñas, autónomas, con archivos delimitados, criterios y entregables. Consultar solo las secciones pertinentes del GDD, índice de tareas y últimos informes; evitar pegar repositorios completos, logs extensos o historial repetido.
Cada agente registra un checkpoint persistente al iniciar y después de cada hito, antes de operaciones largas y antes de cambiar de chat: tarea, estado, archivos, rama/commit, cambios sin commit, pruebas reales, decisiones, bloqueos, siguiente acción exacta y referencias. Guardar avances coherentes en GitHub sin sobrescribir trabajo ajeno; si hay cambios incompletos, conservarlos en rama de trabajo identificada. No esperar a terminar para documentar.
Si hay indicador fiable de contexto, usar como umbral preventivo orientativo el 60–70% y preparar relevo antes de agotarlo; si no existe indicador, limitar alcance y longitud por hitos, sin inventar porcentajes. Ante señales de pérdida de contexto, detener nuevas modificaciones, guardar checkpoint y pedir a Claude reasignar a un chat nuevo. Claude inicia el relevo con un paquete breve de continuidad y verifica rama, commit, estado y siguiente paso; no reiniciar tareas ni repetir pruebas válidas. Mantener un índice central actualizado. No garantizar que nunca se alcance un límite técnico; el objetivo es que ninguna interrupción implique pérdida de trabajo o información.

## 19. Arranque aprobado: prototipo primero y presupuesto 3D
El director proporcionará inicialmente tres cuentas de Tencent Hunyuan 3D Studio en el navegador de Claude, con cinco créditos diarios por cuenta (15 créditos diarios nominales en total, sujetos a verificación de saldo y condiciones del proveedor). Claude coordina la asignación de recursos dentro de los usos permitidos; no crear cuentas, automatizar rotaciones para eludir límites ni gastar créditos adicionales sin permiso. No registrar credenciales en GitHub. El objetivo anterior de 30 créditos/día queda como posible ampliación futura, no presupuesto inicial.
No comenzar construyendo el juego completo. Primera entrega: prototipo jugable de la base, con una parcela pequeña, movimiento FPS, cosecha manual, inventarios separados, horno básico, transformación visible, recogida de palomitas, entrega de 100 unidades, monedas y primera mejora de bolsa. Usar únicamente modelos imprescindibles: planta/mazorca, grano, palomita, horno, recipiente y elementos básicos de entrega; reutilizar geometría y materiales cuando proceda. Priorizar conceptos aprobados antes de generar 3D. Los placeholders se permiten solo durante desarrollo y deben identificarse.
Claude divide esta entrega en tareas pequeñas: mecánicas y economía; concepto visual; modelos/texturas; integración; feedback audiovisual; QA y jugador crítico. Mantener checkpoints y turnos de prueba según secciones 15–18. Validar el bucle completo en Play, guardado/carga, satisfacción, legibilidad y rendimiento con evidencias. No avanzar a robots, fábricas, sectores espaciales ni campaña completa hasta que el prototipo funcione, se revise críticamente y el director apruebe la siguiente fase. Después incorporar herramientas, automatización y expansión de forma incremental, una entrega jugable cada vez. La máxima calidad se aplica al alcance de cada fase, no implica construir todo de golpe.
