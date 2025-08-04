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
- Utilizan una clase `Bullet` con velocidad y dirección definidas.
- Si una bala colisiona con un enemigo, el enemigo recibe daño y la bala se elimina.

---

## Sistema de colisiones

Se utiliza un **sistema desacoplado basado en el patrón Visitor** para manejar las colisiones entre entidades.

- Cada entidad puede ser "visitada" por otra y definir su comportamiento de colisión.
- Por ejemplo, una `Bullet` al colisionar con un `Enemy` le causa daño, mientras que si colisiona con una `Wall`, se destruye sin efecto.

---

## Ítems recogibles

Se implementaron entidades tipo `Item` que pueden ser recogidas por el jugador.

- Al colisionar con el jugador e interactuar con el item (presionar E) será agregado al inventario, el cual se vera provisoriamente en el HUD. 
- Luego de ser recogidos, los ítems se eliminan del mapa.

---

## Salud del jugador y enemigos

Cada entidad que puede recibir daño (jugador o enemigos) tiene un sistema de **salud (health)**.

- Cuando la salud llega a 0, la entidad se destruye.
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

Todas las entidades implementan una interfaz `Renderable`, lo que permite dibujarlas mediante un `SpriteBatch` centralizado. Por otro lado tenemos diferente tipos de entidades (vivas y no vivas) una de ellas (vivas) implementan `Updatable` que nos sirve para actualizar en si la entidad, toda esta lógica logramos centralizarla en un `EntityManager` que forma parte de `GameplayContext`.

- Se renderizan con su propia textura.
- Si una textura no se carga correctamente, se usa una **imagen placeholder** para evitar errores.
- Pueden tener lógica de update algunas entidades, son separadas en 2 ArrayList. 