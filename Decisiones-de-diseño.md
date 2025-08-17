# Decisiones de Diseño

Esta sección documenta las decisiones de diseño tomadas durante el desarrollo de *Halo of War*. Se explican los motivos detrás de ciertas implementaciones para garantizar escalabilidad, mantenimiento y claridad en el código.

---

## Arquitectura basada en ECS (Entity Component System)

El sistema de entidades se refactorizó a un ECS. Ahora una entidad (Entity) es solo un contenedor genérico de componentes, sin lógica propia.
Cada comportamiento (movimiento, colisión, renderizado, etc.) se implementa como un componente o un sistema que opera sobre componentes.

**Ventajas:**
- Desacoplamiento completo entre datos y comportamiento.
- Reemplaza la herencia rígida por composición flexible.
- Facilita agregar o quitar capacidades a una entidad simplemente añadiendo o removiendo componentes.
- Permite escalar el proyecto con menos duplicación de código.

---

## Componentes y Sistemas

- Componentes: encapsulan datos (HealthComponent, CollisionComponent, TransformComponent, etc.).
- Sistemas: contienen la lógica y procesan entidades que poseen un conjunto específico de componentes (RenderSystem, CollisionSystem, MovementSystem, etc.).

**Motivación:**
- Evitar el acoplamiento entre lógica y representación de los objetos.
- Facilitar pruebas unitarias al poder testear sistemas por separado.
- Mejorar la mantenibilidad y la extensión futura.

---

## Comunicación mediante EventBus

Se adoptó un EventBus para manejar comunicación desacoplada entre sistemas.

**Ventajas:**
- Reduce dependencias directas entre sistemas.
- Mejora la claridad en el flujo de eventos del juego.
- Facilita agregar nuevas reacciones sin modificar la lógica existente.

---

## Estructura modular con `GameContext`

Se diseñó una clase `GameContext` para contener las dependencias principales del juego (como `GameplayContext`, `InputManager`, etc.).

**Objetivo:**
- Inyectar dependencias de forma más ordenada.
- Facilitar pruebas y modularidad.
- Evitar el uso excesivo de `static`.

---

## Sistema de colisiones en ECS

El patrón Visitor se descartó junto con la herencia de entidades.
Ahora las colisiones se gestionan a través de un CollisionComponent y un CollisionSystem que:

- Detecta interacciones físicas.
- Publica eventos al EventBus para que otros sistemas decidan la respuesta.

---

## Gestión de errores

Operaciones (como la carga de imágenes) están rodeadas con `try-catch`, devolviendo valores por defecto para mejorar la tolerancia a fallos.

---

## Sistema de menús modular

Las pantallas (MenuScreen, SettingsScreen, GameScreen, etc.) siguen organizadas como módulos reutilizables con lógica común compartida.
Este aspecto no se ve afectado directamente por el ECS.

---
## Gestión de dependencias con GameContext

Se mantiene GameContext como punto central de dependencias principales del juego (input, managers, etc.).
Permite:

- Menos uso de static.
- Mayor modularidad y testeo.

---

## Idioma del desarrollo y del juego

El proyecto fue desarrollado utilizando el **inglés** como idioma principal en el código fuente, nombres de clases, métodos, variables y estructuras internas.

Sin embargo, los **textos visibles para el jugador (como menús y mensajes)** están en **español**, ya que el juego está dirigido a un público hispanohablante.

**Motivaciones:**
- Al investigar llegamos a la conclusión de que el inglés es un estándar en la industria del software, lo que facilita el mantenimiento, la documentación y la colaboración con otros desarrolladores.
- El nombre del juego (*Halo of War*) ya está en inglés, por lo que seguir ese estilo mantiene la coherencia.


---

## 🔮 Proyecciones y mejora continua

Se espera continuar mejorando la arquitectura del proyecto aplicando cada vez con mayor profundidad los principios **SOLID**, especialmente:

- **Responsabilidad única**: dividiendo lógicas específicas en clases o métodos separados.
- **Abierto/cerrado**: permitiendo extender funcionalidades sin modificar lo ya existente.
- **Inversión de dependencias**: desacoplando cada vez más los componentes entre sí.

Estas mejoras están orientadas a lograr un proyecto más **escalable**, **mantenible** y **seguro**, desde el punto de vista de la estabilidad del código.

---

