# Desafíos y Soluciones

A lo largo del desarrollo de *Halo of War*, surgieron diversos desafíos técnicos y de diseño. A continuación se documentan los más relevantes junto a las soluciones aplicadas o propuestas.

---

## Complejidad al crear entidades con múltiples dependencias

**Problema:**  
A medida que las entidades del juego (como `Bullet`, `Enemy`, `Item`, etc.) requerían más dependencias para funcionar correctamente (por ejemplo, referencias a `GameContext`, `CollisionManager`, texturas, etc.), la creación directa se volvió engorrosa y propensa a errores.

Esto dificultaba:
- La legibilidad del código.
- El mantenimiento y la expansión.
- La responsabilidad clara de qué parte del sistema debía encargarse de cada cosa.

**Solución aplicada:**  
Se implementaron **fábricas especializadas** (como `BulletFactory`, `EnemyFactory`) que reciben el `GameContext` y se encargan internamente de construir la entidad completamente configurada.

**Beneficios obtenidos:**
- Se redujo drásticamente la repetición de código al crear entidades.
- Aumentó la **legibilidad** y la claridad del flujo de creación.
- Se logró una mejor **separación de responsabilidades**, al delegar la lógica de instanciación y configuración a las fábricas.
- Se facilitó la incorporación futura de variantes o configuraciones específicas por tipo.

---

## Colisiones rígidas y acopladas

**Problema:**  
Inicialmente, las colisiones entre entidades eran controladas con `instanceof` o chequeos manuales, lo que hacía difícil escalar el sistema sin romper el código existente.

**Solución aplicada:**  
Se implementó el **patrón Visitor**, permitiendo manejar la lógica de colisión de forma desacoplada.

- Cada entidad puede aceptar un "visitante" que define cómo debe actuar ante colisiones específicas.
- Esto permite agregar nuevas interacciones sin modificar el comportamiento anterior.

---

## Exceso de acoplamiento y acceso global con uso de estáticos

**Problema:**  
Inicialmente, muchas dependencias como `SpriteBatch`, `ShapeRenderer`, `InputManager`, `EntityManager`, entre otras, eran accesibles mediante campos `static`. Esto generaba un acceso global descontrolado y sin filtros.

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

