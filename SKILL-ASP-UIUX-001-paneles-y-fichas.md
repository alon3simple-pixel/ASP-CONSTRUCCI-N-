# SKILL UI/UX ASP — Paneles carpeta y fichas en láminas

**ID:** SKILL-ASP-UIUX-001  
**Versión:** 0.1.0  
**Estado:** Aplicada como criterio visual inicial  
**Ámbito:** Interfaces de arquitectura, documentación interactiva, revisión y comentarios ASP.

## 1. Propósito

Diseñar interfaces comprensibles y coherentes donde la forma visual expresa la jerarquía y la función. La skill gobierna la estructura visual, interacción, accesibilidad y verificación de paneles y fichas.

## 2. Decisión morfológica aprobada

Hay dos escalas visuales distintas y no deben confundirse:

- **Paneles grandes: carpeta física integrada.** El encabezado funciona como pestaña estructural de la carpeta. El cuerpo continúa debajo como una única superficie. No debe percibirse como dos tarjetas separadas.
- **Fichas individuales: láminas superpuestas minimalistas.** La pestaña de contenido y la pestaña de comentarios son dos láminas de una misma familia, con solapamiento sutil. La lámina activa se conecta con el panel de contenido; la inactiva queda visualmente detrás.

## 3. Sistema de panel grande

- Fondo principal gris oscuro: referencia inicial `#252B30`.
- Superficie de pestaña/relieve: `#303943`.
- Borde: gris acero de contraste suficiente.
- Texto principal: blanco humo `#F4F6F3`.
- Texto secundario: gris claro legible.
- Encabezado y cuerpo comparten borde lateral y continuidad de fondo.
- El encabezado tiene esquinas superiores redondeadas; el cuerpo, esquinas inferiores.
- Una pequeña pestaña superior puede sobresalir del encabezado, como carpeta física.
- Evitar huecos entre encabezado y cuerpo, bordes duplicados o sombras que separen artificialmente las partes.

## 4. Sistema de fichas

- La ficha es una unidad de contenido y no un botón.
- Dos solapas: contenido con el nombre de la ficha; comentarios con icono únicamente.
- Ambas comparten radios, borde, altura, tipografía y lenguaje geométrico.
- El solapamiento es leve y ordenado; no debe ocultar títulos ni reducir áreas de interacción.
- La lámina activa se une al panel mediante continuidad de fondo y desaparición del borde inferior.
- La inactiva se desplaza unos pocos píxeles hacia atrás y usa una superficie secundaria.
- El panel conceptual mantiene gris oscuro de forma permanente.
- La vista de comentarios mantiene el mismo marco visual; cambia el contenido, no la identidad cromática del componente.

## 5. Interacción y accesibilidad

- Cada ficha administra su propio estado de contenido/comentarios.
- El control de comentarios muestra solo el icono, pero debe tener nombre accesible y tooltip.
- Los controles deben funcionar con teclado y mostrar foco visible.
- El estado seleccionado debe expresarse mediante posición, borde y contraste, no solo por color.
- Las transiciones son breves y no alteran dimensiones ni provocan saltos de layout.
- Respetar `prefers-reduced-motion`.
- El texto y los controles deben conservar contraste legible en escritorio y móvil.

## 6. Persistencia y exportación

- Los comentarios pertenecen a una ficha identificable, no a la sección en general.
- La persistencia debe sobrevivir al cambio de pestaña y a la recarga.
- La exportación debe mantener jerarquía, contenido, tareas asociadas y vínculo entre ficha y comentario.
- Cada comentario exportado debe introducirse con la expresión «El usuario comentó:».
- La interfaz debe indicar de forma verificable cuántas fichas tienen comentarios.

## 7. Método obligatorio

1. Recuperar el requisito original y las correcciones previas.
2. Definir jerarquía: panel grande, sección, ficha, pestaña, contenido y comentario.
3. Elegir patrón profesional adecuado; no improvisar una colección de botones.
4. Establecer tokens de color, radios, bordes, sombras, capas y estados.
5. Implementar el componente de forma coherente, evitando parches contradictorios acumulados.
6. Validar sintaxis y semántica.
7. Inspeccionar en navegador real en escritorio y móvil.
8. Probar selección, foco, comentarios, persistencia, recarga y exportación.
9. Corregir y repetir las pruebas afectadas.
10. Registrar por separado lo implementado y lo que fue efectivamente probado.

## 8. Criterios de aceptación

La interfaz no se aprueba si:
- el panel grande no se lee como una carpeta integrada;
- el encabezado y el cuerpo parecen tarjetas separadas;
- las solapas parecen botones genéricos pegados sobre la ficha;
- la lámina activa no se conecta visualmente con su panel;
- el panel conceptual deja de ser gris oscuro;
- el icono de comentarios muestra texto visible no solicitado;
- las fichas pierden su identidad o sus comentarios al cambiar de pestaña;
- la experiencia se rompe en móvil o con teclado;
- se declara verificada sin inspección y prueba real.

## 9. Regla de evidencia

Separar siempre:
- **Implementado:** cambio escrito y guardado.
- **Validado técnicamente:** estructura, sintaxis y reglas verificadas.
- **Probado visualmente:** inspección en navegador real.
- **Probado funcionalmente:** interacciones, persistencia y exportación ejecutadas.

No declarar una etapa superior por haber completado una inferior.

## 10. Referencia de aplicación

Aplicación inicial: `ASP-arquitectura-NS-revision-comentada.html`.

La decisión morfológica aprobada para este artefacto es: **paneles grandes como carpeta física integrada; fichas como láminas superpuestas minimalistas**.
