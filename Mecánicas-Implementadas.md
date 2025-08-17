# Mecánicas Implementadas

En esta sección se detallan las mecánicas implementadas hasta el momento en *Halo of War*, incluyendo tanto el comportamiento del jugador como de los enemigos, ítems y sistemas generales.

---

## Movimiento del jugador

El jugador puede moverse libremente en cuatro direcciones (arriba, abajo, izquierda, derecha) utilizando las teclas **WASD**.

Además:
- Las colisiones con el entorno bloquean el movimiento, evitando atravesar paredes u obstáculos.

---

## Disparo del jugador

El jugador puede disparar presionando el **clic izquierdo con el mouse**.

- Las balas se generan al frente del jugador.
- Utilizan una clase `BulletComponent` con velocidad y dirección definidas.
- Si una bala colisiona con una entidad que tiene `HealthComponent`, recibe daño y la bala se elimina.

---

## Sistema de colisiones

Se utiliza un CollisionSystem que procesa todas las entidades que poseen un CollisionComponent y publica eventos mediante el EventBus para que otros sistemas reaccionen según corresponda.

Ventajas:

- Desacopla los datos (componentes) de la lógica (sistemas).
- Facilita agregar nuevas interacciones sin tocar código existente.
- Escala fácilmente a más tipos de colisiones y entidades.

---

## Ítems recogibles

Se implementaron entidades que contienen `PickupComponent` que pueden ser recogidas por el jugador.

- Al colisionar con el jugador e interactuar con el item (presionar E) será agregado al inventario, el cual se vera provisoriamente en el HUD. 
- Luego de ser recogidos, los ítems se eliminan del mapa.

---

## Salud del jugador y enemigos

Cada entidad (que se le define por el componente de `HealthComponent`) que puede recibir daño tiene un sistema de **salud (health)**.

- Cuando la salud llega a 0, la entidad se muere.
- En el caso del jugador, si su salud llega a 0, se activa la **pantalla de Game Over**.

---

## Pantallas y navegación

El juego cuenta con distintas pantallas, cada una con su propia lógica y renderizado:

- **Pantalla de Menú Principal**
- **Pantalla de Juego**
- **Pantalla de Configuración (Graficos, Sonido, etc.)**
- **Pantalla de Game Over**
- **Pantalla de Pausa**

Cada pantalla hereda de una clase base (`Menu` o similar) que maneja los botones y la navegación.

---

## Renderizado y actualización de entidades

El renderizado y la actualización de entidades se realizan mediante sistemas específicos que procesan componentes, en lugar de que cada entidad tenga su propia lógica.

- RenderSystem: procesa entidades que tienen un RenderComponent y dibuja sus texturas usando un SpriteBatch centralizado.
- MovementSystem, HealthSystem, u otros sistemas procesan entidades con los componentes correspondientes (MovementComponent, HealthComponent, etc.) para actualizar su estado.
- Si una textura no se carga correctamente, el RenderSystem utiliza una imagen placeholder para evitar errores en tiempo de ejecución.
- Los sistemas mantienen listas de entidades según los componentes que poseen y las procesan de manera centralizada.