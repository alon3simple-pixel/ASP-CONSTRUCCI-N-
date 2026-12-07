# SKILL UI/UX ASP — Paneles integrados y fichas en láminas

**ID:** SKILL-ASP-UIUX-001  
**Versión:** 0.2.0  
**Ámbito:** Interfaces ASP de arquitectura, documentación interactiva y revisión.

## 1. Decisión morfológica

- **Paneles grandes:** carpeta física integrada. Encabezado y cuerpo forman una sola superficie continua, con una pestaña estructural pequeña en el borde superior.
- **Fichas individuales:** láminas superpuestas minimalistas. Las solapas son extensiones de la propia ficha, no botones flotantes.

## 2. Lenguaje visual

- Panel conceptual: gris oscuro permanente, referencia `#252B30`.
- Relieve de carpeta y lámina inactiva: `#303943` / `#354149`.
- Borde gris acero discreto.
- Texto blanco humo `#F4F6F3`; secundario gris claro.
- Naranja ASP `#F59A5A` reservado para foco y énfasis puntual.
- Radios consistentes y pequeños.
- Sombras mínimas o nulas.
- Sin diagonales decorativas, brillos, gradientes ornamentales ni profundidad exagerada.

## 3. Panel grande — carpeta integrada

- Encabezado y cuerpo comparten color, borde lateral y continuidad.
- Encabezado con esquinas superiores; cuerpo con esquinas inferiores.
- Una pestaña superior pequeña sugiere carpeta física.
- Sin espacio entre encabezado y cuerpo ni bordes duplicados en la unión.
- El panel conceptual permanece oscuro en todos sus estados.

## 4. Ficha individual — láminas minimalistas

- El contenedor no agrega una tarjeta decorativa adicional.
- Solapa de contenido: nombre de la ficha.
- Solapa de comentarios: icono únicamente.
- Ambas comparten altura, radios, borde y tipografía.
- La lámina activa se integra con el panel mediante fondo continuo y borde inferior abierto.
- La inactiva queda ligeramente detrás mediante superposición sutil.
- Sin rotaciones, grandes desplazamientos, sombras fuertes ni botones genéricos.
- Cambiar a comentarios no altera el fondo gris oscuro del panel.

## 5. Interacción y accesibilidad

- Cada ficha tiene estado independiente.
- El icono tiene nombre accesible aunque no muestre texto.
- Foco visible, navegación por teclado y contraste suficiente.
- Hover discreto, sin saltos de tamaño.
- Respetar `prefers-reduced-motion`.
- Comentarios vinculados a cada ficha y persistentes.

## 6. Método obligatorio

1. Leer DOM y CSS existentes antes de intervenir.
2. Identificar estilos heredados y pseudoelementos que interfieran.
3. Definir jerarquía visual antes de escribir CSS.
4. Sustituir bloques contradictorios en lugar de acumular parches.
5. Separar presentación de lógica y persistencia.
6. Validar sintaxis.
7. Inspeccionar en navegador real en escritorio y móvil.
8. Probar pestañas, foco, comentarios, persistencia y exportación.
9. Documentar por separado lo implementado y lo realmente probado.

## 7. Criterios de rechazo

Rechazar si el encabezado parece una tarjeta distinta del cuerpo; si las solapas parecen botones flotantes; si hay demasiadas capas, bordes o sombras; si el concepto deja de tener fondo gris oscuro; si comentarios muestra texto visible; o si no se ha probado la interfaz real.

## 8. Evidencia

- **Implementado:** código guardado.
- **Validado técnicamente:** sintaxis y estructura verificadas.
- **Probado visualmente:** inspección real en navegador.
- **Probado funcionalmente:** interacción, persistencia y exportación ejecutadas.

No declarar una etapa completada sin su evidencia correspondiente.

**Aplicación:** `ASP-arquitectura-NS-revision-comentada.html`.
