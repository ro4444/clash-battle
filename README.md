⚔️ Clash Battle

Clash Battle es un juego de batallas de arena para navegador, desarrollado como proyecto personal y actualmente en fase de prototipo y pruebas.

El objetivo del proyecto es desarrollar progresivamente un juego de estrategia en tiempo real basado en cartas, con tropas, edificios, hechizos, torres, gestión de elixir, combate y sistemas de IA.

🟡 Estado actual: Prototype / Active Development

El juego se encuentra en desarrollo activo. Las mecánicas, estadísticas, IA, pathfinding y contenido pueden cambiar durante las pruebas.

🎮 Jugar al prototipo

👉 Jugar a Clash Battle

El enlace se actualizará cuando la versión de GitHub Pages esté publicada.

El juego está diseñado para ejecutarse directamente desde el navegador, sin necesidad de instalar software adicional.

🧠 Sobre el proyecto

Clash Battle nació como un proyecto personal para experimentar con el desarrollo de videojuegos para navegador y construir progresivamente un sistema de combate basado en cartas.

Actualmente el proyecto se encuentra en una fase temprana en la que la prioridad es conseguir un núcleo jugable estable antes de ampliar considerablemente el contenido.

El desarrollo se centra especialmente en:

Sistemas de combate.
IA de las unidades.
Pathfinding.
Gestión del elixir.
Sistema de cartas.
Comportamiento de tropas.
Torres y edificios.
Hechizos.
Proyectiles.
Daño en área.
Animaciones y efectos visuales.
Balance del juego.
⚔️ Gameplay

Las partidas se desarrollan en una arena dividida por un río y varios puentes.

El jugador dispone de elixir para desplegar diferentes cartas y debe utilizar sus tropas, edificios y hechizos para atacar las torres enemigas mientras defiende las propias.

El objetivo es conseguir una ventaja estratégica mediante la combinación de diferentes unidades y el uso eficiente del elixir.

🃏 Cartas actuales
⚔️ Tropas
⚔️ Guerrero
Estadística	Valor
Coste	3
Vida	100
Daño	50
Velocidad	40
Alcance	43
Velocidad de ataque	1.3 s

Tropa básica de combate cuerpo a cuerpo.

🏹 Arqueras ×2
Estadística	Valor
Coste	3
Vida	80
Daño	30
Velocidad	54
Alcance	112
Velocidad de ataque	2.0 s

Dos unidades rápidas de apoyo a distancia.

🛡️ Tanque
Estadística	Valor
Coste	5
Vida	450
Daño	20
Velocidad	25
Alcance	44
Velocidad de ataque	1.0 s

Unidad resistente diseñada para absorber grandes cantidades de daño.

🔮 Mago
Estadística	Valor
Coste	4
Vida	150
Daño	50
Velocidad	45
Alcance	150
Velocidad de ataque	1.4 s
Radio de splash	100

El Mago es una unidad de ataque a distancia con daño en área.

El objetivo principal recibe el daño completo, mientras que los objetivos secundarios dentro del área reciben una fracción del daño.

El daño de área está limitado para evitar que el Mago resulte excesivamente poderoso frente a grupos de unidades.

🗡️ Caballero
Estadística	Valor
Coste	4
Vida	270
Daño	31
Velocidad	50
Alcance	44
Velocidad de ataque	1.05 s

Tropa equilibrada entre resistencia, velocidad y daño.

✨ Hechizos
🏹 Flechas
Estadística	Valor
Coste	3
Daño	105
Radio	80

Hechizo de daño en área.

Actualmente cuenta con efectos visuales de lluvia de flechas, impactos y ondas de impacto.

❄️ Congelación
Estadística	Valor
Coste	4
Daño	35
Radio	90
Duración	5 s

Hechizo destinado a controlar tropas y torres enemigas mediante congelación.

🏰 Edificios
⚡ Torre Tesla
Estadística	Valor
Coste	4
Vida	250
Daño	35
Alcance	130
Velocidad de ataque	1.3 s
Radio	60
Visión	140

Edificio defensivo especializado en atacar objetivos a distancia.

💧 Arena

La arena actual incluye:

Río central.
Dos puentes.
Dos líneas principales de avance.
Torres del jugador.
Torres enemigas.
Zona de despliegue.
Sistema de profundidad visual.
Diferentes escalas dependiendo de la posición de las unidades.

El sistema de navegación se encuentra todavía en desarrollo.

⚠️ El pathfinding es actualmente uno de los sistemas experimentales del proyecto y puede presentar comportamientos inestables durante partidas con muchas unidades.

⚡ Sistema de Elixir

El juego utiliza un sistema de elixir para limitar el despliegue de cartas.

Características actuales:

Máximo de 10 elixir.
Regeneración automática.
Elixir independiente para jugador y enemigo.
Costes individuales para cada carta.
Sistema de doble elixir durante la parte final de la partida.
Herramientas de depuración para facilitar las pruebas.
🤖 IA y Pathfinding

La IA se encuentra actualmente en desarrollo.

Las unidades pueden:

Detectar enemigos.
Seleccionar objetivos.
Atacar objetivos.
Avanzar hacia objetivos.
Utilizar ataques cuerpo a cuerpo.
Utilizar proyectiles.
Interactuar con torres y edificios.
Separarse de otras unidades.

El pathfinding y el movimiento de grupos todavía requieren bastante trabajo.

Los principales objetivos de esta parte del desarrollo son:

Reducir bloqueos entre unidades.
Mejorar el comportamiento en los puentes.
Evitar movimientos circulares.
Mejorar la navegación de grupos grandes.
Mantener rutas estables.
Mejorar la selección de rutas.
Conseguir un comportamiento más natural de las tropas.
💥 Sistema de combate

Actualmente existen diferentes tipos de ataques:

Combate cuerpo a cuerpo

Las unidades atacan directamente a objetivos dentro de su alcance.

Ataques a distancia

Las unidades pueden lanzar proyectiles hacia objetivos enemigos.

Daño en área

Algunos ataques pueden afectar a múltiples enemigos cercanos al punto de impacto.

El sistema distingue entre:

Objetivo principal.
Objetivos secundarios.
Unidades aliadas.
Unidades enemigas.
Torres aliadas.
Torres enemigas.

Esto permite evitar que los ataques de área dañen accidentalmente las estructuras o unidades del propio equipo.

🎨 Efectos visuales

El prototipo cuenta actualmente con diferentes efectos visuales:

Proyectiles.
Impactos.
Explosiones.
Ataques de unidades.
Efectos de muerte.
Partículas.
Destrucción de torres.
Lluvia de flechas.
Efectos de congelación.
Animaciones de ataque.
Animaciones de aparición.
Ciclo visual de día y noche.

Estos sistemas continúan siendo mejorados durante el desarrollo.

🧪 Estado del desarrollo
Actualmente implementado

Arena básica

Río y puentes

Torres

Sistema de elixir

Sistema de cartas

Tropas

Edificios

Hechizos

Combate

Proyectiles

Daño en área

Sistema de vida

Destrucción de unidades

Destrucción de torres

IA básica

Sistema de objetivos

Temporizador

Sistema de coronas

Efectos visuales

Herramientas de depuración

En desarrollo

Mejorar pathfinding

Mejorar IA

Mejorar navegación de grupos

Balance de cartas

Nuevas tropas

Nuevos edificios

Nuevos hechizos

Nuevas habilidades

Mejoras de interfaz

Más efectos visuales

Sonido

Música

Optimización

Nuevos modos de juego

🛠️ Desarrollo

Clash Battle se desarrolla como un proyecto personal y experimental.

Durante el desarrollo se utilizan herramientas de inteligencia artificial como asistencia para programación, depuración, experimentación y generación de ideas.

Las decisiones sobre diseño, mecánicas, balance, pruebas y evolución del proyecto se realizan de forma iterativa durante el desarrollo.

El código se encuentra en evolución constante y puede sufrir modificaciones importantes entre versiones.

📌 Filosofía del proyecto

El objetivo actual no es intentar producir inmediatamente un juego terminado.

La prioridad es:

Construir → probar → detectar problemas → corregir → equilibrar → ampliar.

Cada sistema se desarrolla progresivamente y se prueba antes de utilizarlo como base para nuevas funcionalidades.

🚧 Roadmap
v0.1 — Prototype

Estado: 🟡 En pruebas

Núcleo jugable.
Cartas iniciales.
Torres.
Elixir.
Combate.
Hechizos.
Edificios.
IA básica.
Efectos visuales.
v0.2 — Gameplay

Objetivos:

Mejorar considerablemente el pathfinding.
Mejorar la IA.
Mejorar el combate entre grupos.
Añadir nuevas cartas.
Ajustar el balance.
Mejorar las animaciones.
Mejorar la interfaz.
v0.3 — Content

Objetivos:

Mayor cantidad de tropas.
Más edificios.
Más hechizos.
Nuevas habilidades.
Nuevas interacciones.
Nuevos efectos.
Futuro

El objetivo a largo plazo es convertir el prototipo en un juego de estrategia en tiempo real más completo, con mayor variedad de cartas, sistemas de progresión, diferentes modos de juego, mejores gráficos, sonido, optimización y una experiencia de usuario más pulida.

⚠️ Aviso

Clash Battle se encuentra actualmente en fase de desarrollo y pruebas.

El juego no representa todavía una versión final.

Las estadísticas, mecánicas, cartas, comportamiento de la IA, pathfinding, interfaz y contenido pueden cambiar sin previo aviso durante el desarrollo.

Los errores y comportamientos inesperados forman parte de esta fase experimental.

📄 Licencia

Este proyecto se encuentra actualmente en desarrollo personal.

La información sobre la licencia y las condiciones de distribución se establecerán posteriormente.

