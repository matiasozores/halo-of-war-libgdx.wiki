# Propuesta del Proyecto - Halo of War

## 1. Concepto General

**Halo of War** es un videojuego de acción-aventura en 2D con vista top-down para PC. Fusiona el universo mitológico de *God of War* con la ciencia ficción militar de *Halo*, creando una historia y jugabilidad únicas. Está inspirado en las mecánicas de *Enter The Gungeon*, incorporando elementos de combate cuerpo a cuerpo y a distancia, con un enfoque multijugador en red.

El juego está siendo desarrollado en **Java 8**, utilizando el framework **LibGDX**.

---

## 2. Objetivo del Proyecto

El objetivo del trabajo es desarrollar un videojuego en red de acción-aventura en 2D para PC, visualmente atractivo que combine los aspectos narrativos y jugables de ambos universos (Halo y God Of War). El objetivo incluye:

- Implementar mecánicas de combate diferenciadas para dos personajes.
- Crear un sistema de niveles con cinemáticas.
- Desarrollar modos multijugador en red y para un solo jugador.
- Incorporar power-ups, NPCs, sistema de logros y personalización.

---

## 3. Alcance del Proyecto

### Alcance Deseable

El videojuego incluirá:

- Un mapa abierto de exploración, con acceso a distintas misiones para avanzar en la historia.
- Interacción con personajes del mapa que brinden información útil.
- Una tienda para mejorar el equipamiento del *Master Chief*.
- Objetos especiales para *Kratos* tras derrotar a jefes, basados en el lore de *God of War 3*.
- Zonas desbloqueables a medida que avanza la historia.
- Cinemáticas en distintos momentos del juego (inicio de niveles, transiciones, etc.).
- Misiones secundarias cortas que otorgan logros o ítems valiosos.
- Sistema de logros para fomentar la rejugabilidad.
- Diferentes dificultades de juego.
- Power Ups funcionales:
  - **Sobre-escudo**: barra de vida adicional temporal.
  - **Camuflaje**: invisibilidad temporal.
  - **Escudo-burbuja**: inmunidad temporal a daños.
- Modos de juego adicionales desbloqueables tras terminar la historia:
  - **Modo de Oleada**: enfrentamiento cooperativo contra oleadas de enemigos.
  - **Modo JcJ**: duelo entre jugadores al mejor de tres.
  - **Modo Jefes**: enfrentamientos selectivos contra jefes.
- Posibilidad de elegir libremente el personaje en los modos adicionales.
- Un guía en el mapa principal que explique controles y funcionalidades.
- Sistema de personalización estética desbloqueable al finalizar la historia.

### Alcance Mínimo

Para el alcance mínimo se busca implementar:

- **Mapa abierto**: un solo mapa con zonas bloqueadas/desbloqueables, exploración libre y acceso claro a las misiones principales.
- **Misiones principales**: al menos 5, conectadas mediante cinemáticas según el progreso.
- **Sistema básico para iniciar misión**: interactuar con puntos específicos del mapa para comenzar.
- **Dos personajes jugables** (*Master Chief* y *Kratos*), con:
  - Combate funcional diferenciado.
  - Sistema de mejora simple (ítems o tienda).
  - Power Ups básicos como *sobre-escudo* y *camuflaje*.
- **Cinemáticas**:
  - Al inicio del juego.
  - Transición a la zona final.
  - Final del juego.
- **Al menos un modo post-historia desbloqueable**: como Modo Oleada o JcJ.
- **Sistema de logros básicos** (mínimo 5):
  - Terminar el juego.
  - Usar un power-up.
  - Derrotar un jefe sin recibir daño.
  - Completar una misión secundaria.
  - Llegar a 10 oleadas en Modo de Oleadas.
- **Personalización estética** desbloqueable al finalizar la historia (mínimo 1-2 aspectos por personaje).
- **Power Ups funcionales**: mínimo 2, como *sobre-escudo* y *camuflaje*.
- **Misiones secundarias opcionales**: cortas, con recompensa (ítem especial o monedas).
- **Interacción básica con NPCs**: diálogos fijos con contexto de historia, instrucciones o tutoriales.

### ¿Qué no abarca el Alcance Mínimo?

El alcance mínimo no incluye funcionalidades avanzadas, sino solo la base funcional del juego. A continuación, lo que **no es obligatorio** implementar en esa etapa:

- **Exploración avanzada** con múltiples zonas o eventos aleatorios.
- **Misiones secundarias complejas** con narrativa o diseño elaborado.
- **Sistema de tienda con mejoras múltiples** o ítems complejos.
- **Todos los modos de juego post-historia** (solo uno es obligatorio).
- **Todos los Power Ups** (se exigen solo 2).
- **Cinemáticas detalladas o por nivel** (solo algunas claves).
- **Personalización estética extensa** (solo 1-2 aspectos mínimos).
- **Interacciones complejas con NPCs** con árboles de diálogo o misiones.
- **Estética visual completamente pulida** (diseño básico es suficiente).
- **Sonido, música o animaciones originales y avanzadas** (no requeridas).

---

## 4. Mecánicas y Jugabilidad
- **Vista**: Top-down 2D.
- **Controles**:
  - Movimiento: `W`, `A`, `S`, `D`.
  - Ataque: Click izquierdo del mouse.
  - Inventario: `I`.
  - Mapa: `M`.
  - Pausa: `Esc`.
- **Combate**:
  - **Kratos**: Combate cuerpo a cuerpo.
  - **Master Chief**: Armas de fuego a distancia.
- **Exploración**: 
  - Recolección de ítems.
  - Acceso a misiones principales y secundarias.
  - Diálogos con NPCs.
  - Uso de tiendas para mejoras.

- **Multijugador**:
  - Modo cooperativo.
  - Conexión entre dos jugadores en red.

- **Un solo jugador**:
  - Alternancia entre personajes usando la tecla `C`.
  - Cooldown de 5 segundos para cambiar.

---

## 5. Historia y Niveles

La trama gira en torno a **Astroth**, una entidad suprema que fusiona los mundos de *Halo* y *God of War*. Los jugadores deben restaurar el equilibrio enfrentando enemigos y jefes mítico-tecnológicos a lo largo de cinco niveles épicos:

1. **El Diluvio del Olimpo** – *Poseidón*
2. **Infierno de Acero** – *Hades*
3. **Sol Sangriento** – *Helios*
4. **Carrera hacia el Fin** – *Hermes*
5. **Rayo Final** – *Zeus*

---

## 6. Investigación y Diseño

Se están investigando y utilizando herramientas y recursos para el desarrollo:

- **LibGDX**: Renderizado 2D, detección de colisiones, manejo de input y pantallas.
- **Tiled**: Creación y edición de mapas en 2D.
- **OpenGameArt.org**: Recolección de sprites, tilesets y recursos gráficos libres.
- **IA Generativa**: Producción de cinemáticas e ideas de diseño conceptual.
- **GitHub**: Control de versiones y documentación del proyecto.
- **Trello**: Gestión de tareas y seguimiento del avance del desarrollo.

---

## 7. Aportes del Proyecto

- **Fusión de Universos**: Integración creativa de *Halo* y *God of War* en una narrativa original.
- **Estética híbrida**: Combina ambientaciones mitológicas con tecnología futurista.
- **Jugabilidad mixta**: Alternancia entre combate cuerpo a cuerpo y a distancia.
- **Diseño de niveles innovador**: Integración de enemigos híbridos, desafíos variados y ambientaciones únicas.



