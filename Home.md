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

![](https://www.geeksandcom.com/wp-content/uploads/2016/03/Enter-the-Gungeon-Screen-1.jpg)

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

![](https://i.ibb.co/3y3cNGNp/KRATOS-Y-MC.png)

**Figura 2.** “Observan una playa invadida por criaturas del mar y patrullas Covenant, el primer combate.” - notar cómo utilizamos las descripciones de los sub-niveles para generar con mayor precisión. 

- **PNJs (Personajes No Jugables):** Con respecto a los diseños de estos personajes utilizaremos herramientas
que generan plantillas de personajes como por ejemplo: 
[Link de plantilla de personaje](https://liberatedpixelcup.github.io/Universal-LPC-Spritesheet-Character-Generator/#?body=Body_color_light&head=Human_male_light)

La idea sería poder generar en abundancia personajes para que se genere una variedad sin perder un tiempo
excesivo en el diseño de estos.

![](https://i.ibb.co/ZRjm32Pn/PNJ.png)

**Figura 3.** Ejemplos que sacamos de otro lugar de lo que podría llegar a hacerse o algo similar


- **Personajes principales y enemigos:** Para los demás diseños de personajes como Kratos y Master chief +
enemigos + Jefes, es donde mayor tiempo nos va a consumir en tema diseño, pero tenemos un plan para
acelerar procesos y que aún así lleguemos bien, el plan es el siguiente:

&nbsp;&nbsp;Primero definimos APROXIMADAMENTE la cantidad de personajes que va ver e hicimos un listado:

&nbsp;&nbsp;1. Kratos

&nbsp;&nbsp;2. Masterchief

&nbsp;&nbsp;3. De halo enemigos como: Grunts, Elites, Jackals, Hunters y los Yanme

&nbsp;&nbsp;4. Jefes como: Helios, Poseidon, Hades, Zeus y Hermes

Luego como segundo paso pensar y probar prompts que funcionen bien para generar un estilo
aproximado de los personajes con IA, probaremos también si puede generar una serie de sprites del
personaje.

Como tercer paso se pasará a revisión manual cada uno de los diseños y nos encargaremos de
realizar las modificaciones correspondientes para que se adapten a lo que queremos mostrar.
○ A partir de eso creamos con herramientas de diseño pixel art los sprites faltantes.

No serán más de 15 los enemigos que vamos a tener que trabajar para esta parte .

- **Texturas/Entorno y Objetos del juego:** Se pensó y llegó a la conclusión de utilizar como base diseños ya
hechos de paginas como OpenGameArt.org que las que son de estilo medieval pueden encajar bien con el
diseño visual de nuestro juego, en caso de notar que se le puede hacer una modificación para que se adapte
bien lo haremos, se adjunta posibles ideas que ya se investigaron pero que estamos en proceso de elección:

[Idea 1](https://opengameart.org/content/pixel-land-15)&nbsp;&nbsp;&nbsp;&nbsp;
[Idea 2](https://opengameart.org/content/liberated-pixel-cup-lpc-base-assets-sprites-map-tiles)&nbsp;&nbsp;&nbsp;&nbsp;
[Idea 3](https://opengameart.org/content/98-pixel-art-rpg-icons)&nbsp;&nbsp;&nbsp;&nbsp;
[Idea 4](https://opengameart.org/content/lots-of-trees-and-plants-from-oga-db32-tilesets-pack-1)

### 2.6 Gestión del Proyecto

- **Control de Versiones:** Aprender a usar sistemas de control de versiones como Git para gestionar el código
fuente del proyecto. Almacenar todo el código de las distintas versiones en un repositorio de Github.

- **Panel de seguimiento de tareas:** Utilizar a lo largo del proyecto una herramienta de seguimiento de tareas
que nos sirva para marcar lo que llevamos hecho del proyecto y lo que falta para una mejor gestión y
organización del proyecto entero. Herramientas como Trello, plantillas de excel o incluso desarrollar nuestra
propia herramienta de organización basada en los requerimientos generales que puedan llegar a tener este
tipos de proyectos basados en juegos.

## 3. Descripción de la propuesta

### 3.1 Concepto y Trama del Juego

En los confines del vacío, donde el tiempo no tiene dominio existe una entidad suprema conocida como Astroth. Un ser con un poder inigualable que lo hace capaz de todo.
Desde su trono estelar, Astroth contemplaba los mundos con un vacío en la mirada, buscando algo que llamara su atención, pero nunca encontraba nada. Fue entonces cuando una idea surgió, brillante y demente: fusionar dos de los universos más poderosos jamás creados.
Así, fijó su mirada en dos realidades opuestas: el salvajismo mitológico de God of War y la guerra tecnológica de Halo. Dos mundos incomparables... hasta ahora.
Movido por su deseo de caos y asombro, Astroth rasgó el tejido de la realidad y abrió un portal entre dimensiones, una brecha sostenida por su voluntad divina. El colapso comenzó. Cielo y tierra se rompieron. Las estrellas temblaron.
Ese portal sería conocido como: El Halo of War — el nexo prohibido entre mundos, donde dioses, soldados y alienígenas lucharán por el dominio de un universo recién nacido.

### 3.2 Vista y Aspecto Gráfico
“Halo of War” se presentará con una vista cenital (top-down), similar a la utilizada en Enter the Gungeons. Los jugadores observan el entorno por encima y este será la misma perspectiva para el combate (explicado más adelante). Los gráficos serán en 2D, con un estilo pixel art, la ambientación del juego debe ser similar a la de God of War pero incluyendo elementos del mundo de Halo para conseguir esa mezcla y sensación de universos corrompidos.

![](https://i.ytimg.com/vi/dtQdwcKtK5E/maxresdefault.jpg)

**Figura 4.** Aspecto gráfico del juego

### 3.3 Controles del Juego
- **Movimiento:** Las teclas de W, A, S, D para mover al personaje en las cuatro direcciones.
- **Interacción:** La tecla E permitirá interactuar con las personas del mapa, recolectar ítems encontrados en el mapa, entrar a lugares (como a una tienda) y acceder a misiones cuando los jugadores estén ubicados en las zonas de niveles.
- **Inventario:** La tecla I permitirá acceder al inventario.
- **Ataque:** Para atacar se utilizara el click izquierdo, y para mover la dirección hacia donde vas a atacar se utilizara el propio mouse moviéndolo hacia los enemigos que deseas derribar con un alcance limitado. La mecánica de combate se explicará más adelante.
- **Menú de Pausa:** La tecla Esc abre el menú de pausa, permitiendo acceder a opciones de configuración, guardar el juego, etc.
Mapa: La tecla M muestra el mapa en el que estás encontrado (por ejemplo el del nivel 1) mostrando las zonas desbloqueadas y las zonas bloqueadas en gris.
- **Casos especiales:**

**Modo un jugador:** Se agrega la funcionalidad de poder alternar entre los dos personajes según se lo necesite, se hará con la tecla C, tiene cooldown de 5 segundos.


### 3.4 Mecánicas de Juego

- **Recolección de Ítems:** Los jugadores pueden recoger ítems que se encuentran en el mapa que serán almacenados en el respectivo inventario.

- **Exploración:** El mapa está construido y diseñado para ambientar al jugador en una especie de mundo corrompido por la mezcla entre los dos juegos. La exploración por este mundo refuerza más esa idea de juego de Aventura, un mundo abierto que no solo se centra únicamente en seguir estructuradamente la historia sino que el usuario tiene la libertad de explorar sus alrededores, esto como ya fue mencionado trae recompensas si encuentra ítems o accede a misiones secundarias que luego se verán recompensadas (con power ups o monedas para comprar cosas en la tienda).

- **Combate:** Los jugadores van a pelear contra enemigos sacados directamente de Halo y Jefes del God of War, metiendo este sentido de juego de Acción, la mecánica de combate es la siguiente: El jugador que controle a Kratos ataca cuerpo a cuerpo infligiendo mucho daño, y el jugador que controle a Master Chief utilizara un arma de fuego disparando secuencialmente a los enemigos. La dirección de ataque se basa en donde se coloque el puntero del mouse dando así una dificultad al juego de tener que apuntar bien si estás con Master Chief (siempre desde una vista top down y con un alcance máximo establecido) o dirigir bien tus ataques con tu espada siendo Kratos.

- **Multijugador:** El juego está pensado principalmente para ser jugado de a dos, cada uno en su computadora. Uno creará la lobby y el otro se deberá unir mediante un código que se generará al estilo PARTY y una vez llena la sala (2/2) el host de la party debe iniciar la partida. Los datos se deben guardar en la computadora del host. Y se podrá retomar el progreso cuando se desee uniéndose los jugadores nuevamente.

- **Un solo jugador:** Se podrá también jugar de a un jugador con la característica de que las mecánicas de juego cambian un poco (explicado en la sección de casos especiales en controles de juego). De esta manera el jugador va tener las mismas posibilidades y herramientas para progresar en la historia sin el jugador 2 y dando esa flexibilidad al juego y no limitarlo a dos jugadores, ya que podrá un solo jugador controlar a los dos personajes, no en simultáneo sino alternándolos. Se adjunta un video donde se explica lo que vamos a hacer:

Video de ejemplo (Minuto 01:00 hasta 01:24): https://www.youtube.com/watch?v=h5LWXMrnWCE 
 
- **Autoguardado:** El autoguardado se ejecutará cuando se complete un nivel, porque se considera que es un avance significativo y es necesario guardar. Igualmente el usuario siempre podrá elegir guardar desde el menú de pausa.

- **Control de inventario:** El jugador o los jugadores van poder controlar el inventario de los personajes y poder equipar lo que sea necesario para el próximo combate, como por ejemplo Kratos podrá cambiar de armas, también se podrá gestionar los ítems que se compren en la tienda (explicado más adelante).

- **Economía del jugador:** Obtendrá monedas al completar misiones principales y secundarias, podrá comprar items de la tienda con esto.

### 3.5 Reglas y Objetivos
- **Exploración:** Se enfatiza mucho en la exploración ya que es el núcleo principal del juego junto a las peleas en los niveles. Deseamos que el mapa abierto permita esa mini exploración aunque sea algo mínimo pero que esté y que se logre complementar con los niveles en sí.

- **Misión Principal y Secundarias:** Completar misiones para avanzar en la trama, desbloquear nuevas áreas y mejorar las stats de los personajes.

- **Misiones puzzles:**
Sería importante la colaboración de los dos personajes.

- **Misiones de acción:** Donde habrá que pelear contra enemigos.

### 3.6 Diseño de Niveles y Mapas

Se presentan las ideas principales de cada una de las misiones y que sirve como hilo conductor para estructurar el juego en sí, ya con esto podemos pensar los elementos que va a tener cada fase, es una idea general de cómo van a ser las cosas pero no con exactitud pero similar, que cumplan con las funciones mencionadas de que sea o combates, puzles y pelea contra jefe.

- &nbsp;&nbsp;**Nivel 1 – “EL DILUVIO DEL OLIMPO”**<br><br>
**Escenario:**<br><br>
**Objetivo:** Derrotar a Poseidón y destruir el canal dimensional entre el mar y el espacio Covenant.<br><br>
Subniveles:
<br>**1.1** _La Costa Perdida_<br>
 Observan una playa invadida por criaturas del mar y patrullas Covenant, el primer combate.
<br>**1.2** _Templo Sumergido_<br>
 Puzzle y combate dentro del santuario de Poseidón inundado.
<br>**1.3** _El Trono Abisal_<br>
 Batalla contra Poseidón, quien ha fusionado su poder con tecnología alienígena.


- &nbsp;&nbsp;**Nivel 2 – “INFIERNO DE ACERO”**<br><br>
**Objetivo:** Destruir el pacto entre Hades y los líderes del Covenant.<br><br>
Subniveles:<br>
<br>**2.1** _Entrada al Tártaro_<br>
 Puzzle en un cementerio de naves y almas._<br>
<br>**2.2** _Río Estigia de Fuego_<br>
 Plataformas móviles y enemigos fantasmales mezclados con unidades Covenant.
<br>**2.3** _Trono de Hades_<br>
 Combate contra Hades en un entorno infernal/mechanizado.


- &nbsp;&nbsp;**Nivel 3 – “SOL SANGRIENTO”**<br><br>
**Objetivo:** Impedir que el Covenant convierta a Helios en un arma de destrucción masiva.<br><br>
Subniveles:<br>
<br>**3.1** _Ruinas del Amanecer_<br>
 Puzzles en una ciudad griega destruida, bajo ocupación Covenant.
<br>**3.2** _Sala del Prisma_<br>
 Bosses intermedios: hunters solares con núcleo de energía de Helios.
<br>**3.3** _Rescate Oscuro_<br>
 Batalla final en el aire contra Helios y naves Covenant.


- &nbsp;&nbsp;**Nivel 4 – “CARRERA HACIA EL FIN”**<br><br>
**Objetivo:** Detener a Hermes antes de que entregue coordenadas multiversales al Covenant.<br><br>
Subniveles:<br>
<br>**4.1** _Ciudad Rota_<br>
 Puzzle y escenario veloz, persecución de Hermes por zonas colapsadas.
<br>**4.2** _Estación Dimensional_<br>
 Zona futurista tomada por Covenant, donde habrán enemigos veloces y débiles.
<br>**4.3** _Batalla Relámpago_<br>
 Hermes usa su velocidad y dispositivos Covenant para dar el combate final.


- &nbsp;&nbsp;**Nivel 5 – “RAYO FINAL”**<br><br>
Subniveles:<br>
<br>**5.1** _Ascenso al Olimpo Prohibido_<br>
 Puzzle Kratos y el Jefe suben por una estructura mitad montaña, mitad nave alienígena.
<br>**5.2** _Salón de las Convergencias_<br>
 Puerta previa al trono de Zeus, repleta de trampas dimensionales.
<br>**5.3** _Dios Supremo_<br>
 Batalla final contra Zeus, fusionado con tecnología del Covenant cambiando de fases y aumentando su poder.

### 3.7 Personajes y Elementos del Juego

#### 3.7.1 Personajes
- **Personajes Jugables**: Los jugadores pueden elegir entre jugar con Kratos y el Jefe Maestro. Cada personaje
ofrece una experiencia de juego distinta basada en su estilo de combate y trasfondo narrativo:

**Kratos**: Personaje mitológico de combate cuerpo a cuerpo y corta distancia, el usara como sus armas
principales a las espadas del caos. Este obtendrá diversos objetos al pasar de nivel que le ayudarán durante el
desarrollo del juego.

**Jefe Maestro (Master Chief)**: Personaje equipado con armamento futurista de combate de largo alcance, con
escudos de energía, armas de fuego y granadas. Este evolucionará su equipamiento dándole poderes
mitológicos que lo ayudarán durante el desarrollo del juego.

![](https://i.ibb.co/pjt46s8W/seleccion.png)

**Figura 5.** Posible selección de personaje cuando se arranque una nueva partida en el caso de hallarse en multijugador


- **PNJs (Personajes No Jugables)**

**Marines**: Personajes aliados que nos ayudarán a enfrentarnos a los enemigos. Se encuentran armados y
equipados de utilidades humanas.

**Covenant**: Personajes hostiles que se encontrarán numerosas veces en enfrentamientos.Se encuentran
armados y equipados de utilidades alienígenas. Algunos de estos se verán adaptados a su entorno (nivel).

**Bestias mitológicas**: Personajes hostiles que se encontrarán numerosas veces en enfrentamientos. Tendrán
habilidades y/o recursos respectivamente de donde provengan.

**Guia**: Será un personaje que se encontrará en el mapa principal, que nos ayudará brindando tutoriales acerca
de diferentes temas.

**Aldeanos**: Personajes que encontraremos en el mapa principal, con los que interactuamos teniendo diálogos.

#### 3.7.2 Elementos del Juego

- **Armas**

**Arma de fuego (Master Chief)**: Arma de largo alcance que dispara proyectiles con precisión y velocidad. Esta
podrá ser mejorada/evolucionada.

**Granada (Master Chief)**: Explosivo de corto alcance usado para causar daño en área. Esta podrá ser
mejorada/evolucionada.

**Espadas del caos (Kratos)**: Armas encadenadas de combate cuerpo a cuerpo.

**Garras de Hades (Kratos)**: Permiten invocar criaturas del inframundo como ataques especiales.

**Cabeza de Helios (Kratos)**: Ciega enemigos momentáneamente.

**Botas de Hermes (Kratos)**: Permiten correr a gran velocidad y aumentar la agilidad.

- **Ítems Recogibles**

**Power ups**: Estas serán utilidades que brindarán efectos que ayuden en el combate a ambos jugadores a la hora de ser recogidos: 

**Sobre-escudo**: Al activarse se añadirá una barra de vida extra en los jugadores, el cual se desactiva hasta que el mismo se agote.

**Camuflaje**: Este hace invisible a los personajes para los enemigos durante un tiempo determinado.

**Escudo-burbuja**: Crea una esfera protectora temporal que hace a los jugadores inmunes a cualquier daño.

- **Ítems de la tienda**

**Mejoras del arma y granada del Jefe maestro**: Estas mejoras proporcionan avances en la jugabilidad del Jefe. Tanto el arma como la granada recibirán evoluciones que le darán distintos poderes. Por ejemplo: Una mejora al arma que haga que dispare balas de fuego, Una mejora en la granada que haga que esta genere una zona venenosa, etc.

**Boosters**: Aquí se presentan diferentes ítems como pociones de salud, velocidad, daño, etc. Estas afectarán al jugador en el momento en que las use.

## 4. Aportes

El desarrollo del proyecto “Halo of War” aporta características únicas al combinar dos juegos y formar una historia fantástica, a continuación se detallan las aportaciones que lo hacen único al juego:

### 4.1 Fusión de Universos
Una de las principales aportaciones es la integración de dos universos populares —Halo y God of War— en una sola historia. Esta fusión permite explorar nuevas dimensiones de los personajes, conflictos y escenarios, generando una historia original que respeta la esencia de ambas franquicias mientras propone una aventura completamente nueva. 

### 4.2 Enriquecimiento de la Jugabilidad
“Halo of War” propone una jugabilidad híbrida que toma lo mejor del combate estratégico a distancia de Halo y lo combina con el combate cuerpo a cuerpo visceral y cinematográfico de God of War. Esta mezcla ofrece una experiencia de juego dinámica, fluida y variada, rompiendo la monotonía de un solo estilo de juego.

### 4.3 Innovación en el Diseño de Niveles y Enemigos
El diseño de niveles y enemigos se ve enriquecido al fusionar mecánicas y criaturas de ambos mundos. Se crean desafíos que requieren tanto estrategia táctica como precisión en el combate cuerpo a cuerpo, generando así enemigos híbridos que obligan al jugador a adaptarse constantemente.

### 4.4 Estética Visual y Ambientación Épica
El juego mezcla la estética futurista y tecnológica de Halo con la atmósfera mitológica, oscura y mística de God of War, logrando escenarios únicos que combinan estructuras tecnológicas con templos antiguos, campos de batalla con ruinas míticas y enemigos biomecánicos con criaturas divinas.

![](https://image-cdn.essentiallysports.com/wp-content/uploads/20210104210000/650051_1140x516.jpg)