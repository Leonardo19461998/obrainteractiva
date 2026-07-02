# agents.md

## Proyecto
Proyecto de arte generativo e interactivo en p5.js para una quinta obra dentro de una serie visual y sonora. La pieza combina dibujo procedural, composición aleatoria, color y detección de audio para crear una experiencia dinámica basada en la interacción con la voz.

## Objetivo general
Desarrollar una obra generativa donde:
- las formas se construyen de manera procedural;
- la composición puede variar de forma controlada o aleatoria;
- la interacción con sonido (voz, silbidos, golpes, tonos graves) modifica visualmente la pieza;
- la experiencia se perciba como una instalación o pieza de arte interactiva, no solo como una animación.

## Estructura del proyecto
- index.html: punto de entrada de la página y panel de control visual.
- sketch.js: lógica principal del sketch, composición, dibujo, audio e interacción.
- style.css: estilos del panel de control y la interfaz.
- libraries/: bibliotecas externas como p5.js y p5.sound.js.

## Concepto artístico
Esta obra se inspira en una serie abstracta de tubos serpenteantes, con:
- estructuras orgánicas o geométricas en forma de tubos;
- cortes y superposiciones que generan profundidad visual;
- paletas de color contrastantes y expresivas;
- transiciones que responden a la intensidad y frecuencia del sonido.

## Principios de desarrollo
- Mantener el código modular y legible.
- Separar claramente:
  - composición visual;
  - lógica de audio;
  - interacción del usuario;
  - rendering de formas.
- Priorizar la coherencia visual sobre la complejidad excesiva.
- Usar parámetros controlables para ajustar ritmo, densidad, color y deformación.

## Reglas de implementación
- Preferir funciones pequeñas y descriptivas.
- Mantener los nombres de variables claros y en español o en un estilo consistente.
- Documentar cambios importantes en el comportamiento visual o sonoro.
- Evitar dependencias innecesarias.
- Probar los cambios visuales y de audio de forma incremental.

## Comportamiento interactivo esperado
- Silencio: la pieza se mantiene en un estado de curvas o forma base.
- Chasquido o golpe: puede modificar el orden de capas o la superposición.
- Sonido grave: puede estirar o transformar la forma hacia una composición más horizontal o plana.
- Sonido agudo: puede alterar la paleta de colores o producir un cambio visual evidente.

## Buenas prácticas
- No romper la experiencia cuando no haya entrada de audio disponible.
- Mantener la interfaz simple y elegante.
- Si cambias el sistema de audio, revisar que no afecte la detección de estados visuales.
- La pieza debe seguir siendo atractiva incluso sin interacción activa.

## Notas para futuras iteraciones
- Explorar nuevas formas de interacción con la voz.
- Añadir variaciones de paleta o ritmo para enriquecer la obra.
- Considerar mejoras en la legibilidad visual cuando varias capas se superponen.
- Mantener la estética abstracta y evocadora propia de la serie.
