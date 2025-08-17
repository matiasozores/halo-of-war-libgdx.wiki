# Desafíos y Soluciones

A lo largo del desarrollo de *Halo of War*, surgieron diversos desafíos técnicos y de diseño. A continuación se documentan los más relevantes junto a las soluciones aplicadas o propuestas.

---

## Cambio de arquitectura a ECS
El proyecto pasó de un modelo basado en herencia de entidades concretas a un ECS (Entity Component System) para mejorar la flexibilidad, escalabilidad y mantenibilidad del código.

**Motivos del cambio:**
- Las entidades concretas (Enemy, Player, Bullet, etc.) acumulaban demasiada lógica interna, lo que dificultaba:
    - Añadir nuevas mecánicas.
    - Modificar o extender comportamientos sin romper código existente.
    - Reusar código entre distintos tipos de entidades.

**Ventajas del ECS:**
- Separación de datos y lógica: los componentes contienen solo datos, y los sistemas procesan la lógica.
- Composición flexible: cualquier entidad puede combinar distintos componentes según lo que necesite, sin crear clases nuevas.
- Escalabilidad: agregar nuevas funcionalidades requiere solo nuevos componentes o sistemas, sin tocar las entidades existentes.
- Mantenimiento más sencillo: el código queda más modular y fácil de testear.
- Reutilización y consistencia: los sistemas aplican reglas de forma uniforme a todas las entidades que poseen los componentes correspondientes.

**Impacto en el proyecto:**
- Se eliminan las clases concretas de enemigos, proyectiles y objetos jugables.
- Se implementan EntityBuilders para crear entidades configuradas con todos los componentes necesarios.
- Los sistemas centrales (MovementSystem, CollisionSystem, RenderSystem, etc.) procesan todas las entidades de forma centralizada.

## Complejidad al crear entidades con múltiples dependencias

**Problema:**  
A medida que las entidades necesitaban más componentes para funcionar correctamente (por ejemplo, HealthComponent, CollisionComponent, RenderComponent, referencias a GameContext, texturas, etc.), la creación manual se volvió engorrosa y propensa a errores.

Esto dificultaba:
- La legibilidad del código.
- El mantenimiento y la expansión.
- La responsabilidad clara de qué parte del sistema debía encargarse de cada cosa.

**Solución aplicada:**  
Se implementaron EntityBuilder y fábricas genéricas que reciben el GameContext y ensamblan entidades completas con todos los componentes necesarios.

**Beneficios obtenidos:**
- Reducción de repetición de código al crear entidades complejas.
- Mayor legibilidad y claridad del flujo de creación.
- Mejor separación de responsabilidades, delegando la inicialización de componentes a los builders.
- Facilita agregar nuevas entidades o variantes simplemente combinando diferentes componentes.

---

## Colisiones desacopladas mediante sistemas

**Problema:**
Anteriormente, las colisiones se controlaban con instanceof o chequeos manuales dentro de las entidades, lo que dificultaba escalar el sistema sin romper código existente.

**Solución aplicada:**
Se implementó un CollisionSystem que procesa todas las entidades con un CollisionComponent y comunica los resultados mediante un EventBus.
- La lógica de colisión ya no reside en las entidades.
- Los sistemas escuchan los eventos de colisión y aplican la respuesta correspondiente (por ejemplo, daño a la salud, destrucción de una bala, activación de un ítem).
- Esto permite agregar nuevas interacciones sin modificar los sistemas existentes.

**Ventajas:**
- Desacoplamiento completo entre datos y comportamiento.
- Escalabilidad y facilidad para agregar nuevos tipos de colisiones.
- Código más mantenible y claro.

---

## Exceso de acoplamiento y acceso global con uso de estáticos

**Problema:**  
Inicialmente, muchas dependencias como `SpriteBatch`, `ShapeRenderer`, `InputManager`, entre otras, eran accesibles mediante campos `static`. Esto generaba un acceso global descontrolado y sin filtros.

Esto provocaba:
- **Falta de seguridad**: cualquier clase podía acceder y modificar recursos sensibles.
- Dificultad para rastrear de dónde venían las dependencias y qué clase usaba qué cosa.
- Pérdida de control sobre el flujo de datos dentro del sistema.
- Acoplamiento fuerte entre componentes que no deberían estar directamente conectados.

**Solución aplicada:**  
Se creó una clase `GameContext` que actúa como contenedor centralizado de dependencias. Esta clase se pasa explícitamente a los objetos que la requieren, aplicando una **forma manual de inyección de dependencias**.

**Beneficios obtenidos:**
- Se evitó el abuso de `static`, mejorando la seguridad general del proyecto.
- Se logró un mayor **encapsulamiento**: ahora cada clase recibe solo lo que necesita. (Aunque aún hay clases acopladas, se avanzó en ese sentido).
- El código se volvió más **legible y controlado**, con flujos de dependencia más claros.
- Las fábricas pueden recibir el `GameContext` y construir entidades totalmente configuradas, lo que simplifica la creación y mejora la organización.
- Se sentaron las bases para seguir aplicando principios como **inyección de dependencias**, escalabilidad y modularidad.

---

## Desafíos y aprendizaje

La transición a un ECS representó un desafío importante en varios niveles:

- **Comprender genéricos en Java:**

Para implementar la clase Entity y permitir que almacenara cualquier tipo de componente de forma segura, fue necesario aprender lo justo y necesario sobre genéricos, casting seguro y manejo de tipos parametrizados. Esto lo logramos a partir de guiarnos con IA y no solo copiar y pegar código (que en ocasiones funciona) sino que también hacer pregunta reiterativas para poder entender lo que hacemos. Porque de no ser así no hubiésemos podido aprovechar los sistemas que hicimos por no entender lo que se hizo.

- **Adopción de ECS:**

Antes de decidirnos por ECS, se probaron otros enfoques como el patrón Visitor para manejar colisiones y lógica de entidades. Esto ayudó a entender los problemas de acoplamiento y a apreciar las ventajas de ECS en términos de composición y flexibilidad.

- **Principios SOLID:**

Esto fue/es/será un problema siempre porque a medida que avanzamos con el proyecto siempre consideramos mantener la escalabilidad, flexibilidad, legibilidad y seguridad. Mientras buscábamos maneras de asegurar esto nos encontramos con estos principios (que incluso el SRP es algo con lo que debemos cumplir si o si) también nos interesó entender y aplicar los demás. Primero que nada entendimos que no íbamos a entender todo de una pero a medida que avanzamos poco a poco fuimos y vamos a ir entendiendo mas sobre los principios y porque son necesarios entenderlos y respetarlos. Esto trajo dolores de cabeza porque nos dimos cuenta que es imposible llegar a tener una arquitectura perfecta que cumpla con todo y nos dimos cuenta al estar cambiando a cada rato de idea, de solución para intentar garantizar todo. Es por eso que decidimos buscar un equilibrio.

- **EventBus y lambdas:**

Para el sistema de eventos, se implementó un EventBus que usa expresiones lambda para manejar suscripciones y notificaciones de eventos de manera concisa y eficiente. Esto permitió desacoplar completamente emisores y receptores de eventos, simplificando la comunicación entre sistemas.

Resultado:

Se logró una arquitectura modular, escalable y mantenible, preparada para agregar nuevas mecánicas sin romper el código existente.

**El equipo adquirió más experiencia práctica en conceptos de programación que trasciende a lo que da la materia, lo que fortalece la base para futuros desarrollos.**
