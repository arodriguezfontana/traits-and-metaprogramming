# Traits en Ruby (Metaprogramación)

Este proyecto consiste en la implementación de un mecanismo de composición de objetos basado en **Traits** para el lenguaje Ruby, utilizando técnicas avanzadas de metaprogramación (introspección e intercesión). 

El objetivo principal fue construir una herramienta genérica y extensible que permita la reutilización de código de grano fino, emulando el comportamiento teórico del álgebra de traits.

## Tecnologías
* Ruby
* RSpec

## Características
* **Álgebra de Traits completa:** Composición simétrica (suma) con propiedades de conmutatividad, asociatividad e idempotencia.
* **Resolución de Conflictos:** Exclusión de métodos (individual y múltiple), definición de alias (<<), y estrategias dinámicas programadas (selección automática, ejecución múltiple e inject/reduce).
* **Validación de Requerimientos:** Soporte para métodos requeridos (requires) con validación en tiempo de ejecución y compatibilidad con la jerarquía de herencia.
* **Protocolo de Reflexión:** Métodos de introspección para consultar la estructura interna tanto de los traits como de las clases que los utilizan.
* **Funcionalidades Avanzadas:** Soporte para que los traits utilicen otros traits y modificación dinámica de traits en tiempo de ejecución con cambios retroactivos.

## Más información
Este proyecto fue desarrollado en grupo junto a 3 compañeros para la materia **Programación Orientada a Objetos 3**. Decidí crear este repositorio ya que no me fue posible hacer un fork del original.