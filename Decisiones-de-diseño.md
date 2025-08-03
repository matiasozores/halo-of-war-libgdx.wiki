# Decisiones de Diseño

Esta sección documenta las decisiones de diseño tomadas durante el desarrollo de *Halo of War*. Se explican los motivos detrás de ciertas implementaciones para garantizar escalabilidad, mantenimiento y claridad en el código.

---

## Arquitectura basada en entidades

Se eligió un sistema basado en una clase abstracta `Entity` que representa cualquier objeto del juego con comportamiento, renderizado y colisiones.

**Ventajas:**
- Facilita la herencia para distintos tipos de entidades (`Player`, `Enemy`, `Bullet`, `Pickup`, etc.).
- Mejora la organización del código y el uso del polimorfismo.
- Permite aplicar principios SOLID.

---

## Sistema de colisiones con patrón Visitor

Inicialmente, las colisiones estaban acopladas con `instanceof`. Se decidió implementar el patrón **Visitor** para manejar interacciones entre entidades de manera desacoplada.

**Motivación:**
- Mejor escalabilidad: agregar nuevas interacciones sin modificar el código existente.
- Separación clara entre lógica de colisión y entidades.

---

## Sistema de gestión de texturas con `TextureManager`

Se centralizó la carga de texturas mediante `TextureManager`, que utiliza un `HashMap` y un `TextureDescriptor`.

**Ventajas:**
- Evita la carga repetida de imágenes.
- Mejora el rendimiento.
- Permite retornar una imagen `placeholder` si una textura no se encuentra, evitando errores en tiempo de ejecución.

---

## Estructura modular con `GameContext`

Se diseñó una clase `GameContext` para contener las dependencias principales del juego (como `GameplayContext`, `InputManager`, etc.).

**Objetivo:**
- Inyectar dependencias de forma más ordenada.
- Facilitar pruebas y modularidad.
- Evitar el uso excesivo de `static`.

---

## Sistema de menús con jerarquía de pantallas

Cada pantalla (`MenuScreen`, `SettingsScreen`, `GameScreen`, etc.) hereda de una clase base `Menu`.

**Razón:**
- Reutilización de comportamiento común (navegación, inputs, renderizado de opciones).
- Facilita el mantenimiento y la adición de nuevas pantallas.

---

## Gestión de errores

Operaciones (como la carga de imágenes) están rodeadas con `try-catch`, devolviendo valores por defecto para mejorar la tolerancia a fallos.

---

## Uso del patrón Fábrica (Factory)

Para la creación de entidades como enemigos, ítems, balas y otros objetos del juego, se implementaron **clases fábrica** específicas encargadas de construir instancias configuradas correctamente.

**Ejemplos:**
- `BulletFactory`
- `EnemyFactory`

**Motivaciones:**
- Evita duplicación de lógica de inicialización.
- Permite encapsular configuraciones específicas (textura, tamaño, comportamiento).
- Mejora la mantenibilidad y testeo.
- Facilita el escalado: si se agregan nuevos tipos de enemigos o proyectiles, basta con extender la fábrica correspondiente.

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

