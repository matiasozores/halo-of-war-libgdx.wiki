# Propuesta detallada del Proyecto - Halo Of War

## 1. Introducción
### 1.1 Objetivo
El objetivo del trabajo es desarrollar un videojuego en red de acción-aventura en 2D para PC, con una vista top-down.
Está inspirado en el estilo visual y narrativo de Halo y God of War, combinando elementos de cada universo. El juego
toma como base las mecánicas principales de Enter The Gungeon, especialmente su sistema de disparos y esquiva tipo
bullet hell, adaptándolas a dos personajes (que serán controlados en diferentes computadoras) con estilos de combate
diferentes: uno con armas de fuego (Master Chief: Halo), y otro con espadas para el combate cuerpo a cuerpo (Kratos:
God Of War), variando las dinámicas del juego respectivamente de los niveles, como puede ser el modo de pelea (pasar
de pelear en una superficie terrestre a pelear en naves, manteniendo la misma perspectiva top-down). El juego se
desarrolla sobre su propia historia, completando las misiones/niveles para ir avanzando en esta (a modo de campaña).
Este videojuego será programado en Java, utilizando la Versión 8 Actualización 431, e integrará el framework LibGdx en su versión 1.12.1.

El propósito del proyecto es desarrollar un videojuego completo (con su historia más las mecánicas y estilo visual
adaptados a la misma) implementando LibGDX para el renderizado 2D, manejar colisiones, gestión del input, uso de
perspectiva top-down, audio, gestión de pantallas (menu principal, menu de pausa, etc) y más. El mismo se llevará a
cabo mediante los conocimientos adquiridos en la materia y el aprendizaje autónomo.
Se espera concretar el proyecto con los objetivos propuestos, dando como resultado un videojuego funcional, atractivo y alineado con las expectativas planteadas en su fase de desarrollo.

![Figura 1](https://www.geeksandcom.com/wp-content/uploads/2016/03/Enter-the-Gungeon-Screen-1.jpg)

**Figura 1.** Imagen del juego Enter The Gungeon

Gameplay: https://www.youtube.com/watch?v=m87x4UN1lsk&t=1767s

### 1.2 Alcance

El alcance del proyecto "Halo of War" involucra la creación del juego utilizando las tecnologías mencionadas, incluyendo tanto la versión de un jugador como la versión multijugador (en red). En términos de contenido y funcionalidades, el alcance se define de la siguiente manera: 

#### 1.2.1 Alcance Deseable
El videojuego incluirá un mapa abierto de exploración, donde se podrán acceder a las diferentes misiones para avanzar con la historia, se podrá interactuar con ciertos personajes que se encuentren por el mapa dando información al jugador, también se agrega una especie de tienda para poder mejorar el equipamiento del Master Chief, y para Kratos cada vez que se derrota a un jefe este obtendrá un objeto adicional respectivo a cada jefe según el lore del juego tradicional de God of War 3 (explicados más adelante) que ayudará a avanzar en la historia. A medida que se avance en la historia se desbloquearan nuevas zonas en el mapa, el cual el jugador va poder explorar y continuar con la historia. El juego tendrá cinemáticas las cuales se podrán presentar en distintos momentos como inicios de niveles.

Esto permitiría el desarrollo de diversos niveles extras (no pensado actualmente) en el juego que se irán desarrollando justamente como extras lo cual trae como resultado un juego más completo y único. Además de completar las misiones principales, también existirían misiones secundarias mucho más cortas que las principales para desbloquear logros dentro del juego y en ocasiones items valiosos para el jugador. Como se mencionó, existirán los logros que le darán ese sentido de rejugabilidad, además de las diferentes dificultades que tendrá el juego en sí (incluso pueden haber logros que tengan que ver con pasarse el juego en cierta dificultad).

El juego dispondrá de power ups, los cuales le brindaran a los personajes ciertos beneficios:
- Sobre-escudo: Al activarse se añadirá una barra de vida extra en los jugadores, el cual se desactiva hasta que
el mismo se agote.
- Camuflaje: Este hace invisible a los personajes para los enemigos durante un tiempo determinado.
- Escudo-burbuja: Crea una esfera protectora temporal que hace a los jugadores inmunes a cualquier daño.

El videojuego contiene diferentes modos de juego los cuales se desbloquearán al terminar el modo historia: 
- Modo de Oleada: Los jugadores lucharán juntos contra las oleadas de enemigos que cada vez serán más
agresivas.
- Modo JCJ: Los jugadores pelearán hasta el mejor de 3.
- Modo Jefes: Los jugadores se enfrentarán contra el jefe que quiera pelear. 

**Aclaración:** En estos modos de juego, los jugadores se encontrarán a libertad de elegir el personaje que deseen usar. Además estos modos de juego no cuentan en progreso para las misiones secundarias.

Se dispondrá de un guía ubicado en el mapa que le explicará a los jugadores los controles y las funcionalidades de las herramientas de cada personaje cuando ellos quieran. Al terminar el modo historia se podrá acceder a un apartado que permite cambiar los aspectos de los personajes. Los mismos serán desbloqueados con ciertos logros del juego.

El juego incluirá el menú principal (lo que se visualizará al iniciar el juego), menú de pausa (como de cualquier juego donde podrá salir al menú principal advirtiéndole que se perderá el progreso por si no lo guardó antes). Por cada nivel el juego guardará automáticamente.

#### 1.2.2 Alcance Mínimo

Se busca desarrollar para el alcance mínimo del proyecto:

- Mapa abierto: Un solo mapa dividido en zonas bloqueadas y desbloqueables a medida que se avanza. Debe
permitir la exploración libre, con acceso claro a las misiones principales para progresar en la historia.

- Misiones principales: Secuencia de misiones que permita avanzar en la historia (mínimo 5). Las misiones
deben estar conectadas con cinemáticas relacionadas con el momento actual del juego.

- Sistema básico para iniciar misión: Acercarse a uno de los puntos que se indiquen en el mapa debe iniciar la
misión y debe ser claro e intuitivo para el jugador.

- Los dos personajes jugables (Masterchief y Kratos): con Combate funcional (cada uno con sus
características), sistema de mejora simple (tienda o ítems sueltos en el mapa), Power Ups básicos como
sobre-escudo y camuflaje (pueden verse modificados, pero powerups deben haber).

- Sistema de cinemáticas: Escenas contextualizadas con el lore del juego por lo menos en el Inicio del juego,
transición a la zona final del juego y en el final del juego.

- Al menos un modo desbloqueable post-historia: Entre las opciones está modo oleada, jugador contra
jugador.

- Sistema de logros básicos: Mínimo de 5 logros, pueden variar pero los principales serían; Terminar el juego,
Usar un power-up, Derrotar un jefe sin recibir daño, Completar una misión secundaria, Llegar a un total de 10
oleadas en el Modo de Oleadas.

- Personalización de los personajes: Solo estética, activable al terminar la historia, por lo menos 1 o 2
aspectos distintos por personaje, se desbloquearán a medida que se completan los logros.

- Power Ups funcionales: Mínimo 2, pueden variar pero principalmente se consideró; Sobre-escudo y
camuflaje.

- Misiones secundarias opcionales: Cortas y simples que te den una recompensa; item especial o monedas
para la tienda.

- Interacción básica con NPCs: Diálogos fijos que brinden; Contexto de historia, instrucciones básicas o tutorial
sobre controles.

## 2. Temas a investigar
### **2.1 Bibliotecas y Frameworks Específicos para Desarrollo de Juegos**
- **LibGdx:** Investigar el uso del framework LibGDX para el desarrollo del juego, incluyendo el proceso de
renderizado 2D, detección de colisiones, manejo de input, implementación de la perspectiva top-down, gestión
de audio, administración de pantallas del juego y no contemplados.

### **2.2 Herramientas de Desarrollo y Plataformas de Despliegue**
- **Software Tiled:** Aprender lo necesario para la creación de mapas y niveles en 2D y ser capaces de
implementarlo dentro del proyecto con LibGdx.

### **2.3 Assets para su Utilización en el Proyecto**
- **Gráficos y Sprites:** Investigar recursos y técnicas para crear o adquirir sprites y tilesets que se adapten al
estilo visual del juego. Como pueden ser recursos de “OpenGameArt.org”, la idea es encontrar posibles
diseños candidatos y realizar las modificaciones necesarias (explicado todo mejor en la propuesta de diseño)

- **Animaciones:** Aprender a crear y gestionar animaciones de personajes y elementos dentro del juego.

### **2.4 Música y Efectos Sonoros**
- **Bancos de Sonido:** Identificar recursos donde se puedan obtener música y efectos sonoros libres de derechos
o con las licencias adecuadas.

### 2.5 Propuesta de diseño
- **Diseño cinemáticas:** Mayoritariamente estas cinemáticas aparecerán al principio, a lo largo de misiones y en
el final del juego. La propuesta en este área, va ser mediante prompts a determinadas IA’s, poder generar un
molde básico de la idea que queremos representar, cada unas de las cinemáticas debe contener como mínimo
una imágen para representar el lore actual del juego, cada imágen va tener su propio texto de los personajes
que están hablando. Este proceso lo aceleramos gracias a la IA, y en ocasiones ajustaremos el diseño
manualmente, a continuación dejamos un ejemplo de lo propuesto, el diseño del texto va ser remodelado a
futuro pero la idea general es la siguiente:

