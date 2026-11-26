# SRS — Especificación de Requerimientos de Software
## Proyecto: Reto del Saber

### 1. Introducción
Este documento describe los requerimientos funcionales y no funcionales de Reto del Saber, un juego educativo de preguntas y respuestas. Sirve como guía para el análisis, diseño y desarrollo del sistema.

### 2. Descripción general
Reto del Saber permite que un jugador inicie una partida, seleccione una categoría, responda preguntas de opción múltiple y consulte su puntuación al finalizar. El sistema está dirigido a estudiantes que desean reforzar conocimientos de forma interactiva. En esta primera versión se considera una experiencia individual y no requiere conexión entre jugadores.

### 3. Requerimientos funcionales

| ID | Descripción | Prioridad | Criterio de aceptación |
|---|---|---|---|
| RF-01 | El sistema debe mostrar una pantalla de inicio con el nombre del juego y la opción para comenzar. | Alta | Al abrir el juego se muestra el título y un botón “Jugar”. |
| RF-02 | El sistema debe permitir seleccionar una categoría de preguntas. | Alta | El jugador puede elegir una categoría disponible antes de iniciar la partida. |
| RF-03 | El sistema debe mostrar una pregunta con cuatro opciones de respuesta. | Alta | Cada pregunta presenta su enunciado y cuatro opciones seleccionables. |
| RF-04 | El sistema debe registrar la opción elegida y determinar si es correcta. | Alta | Después de seleccionar una opción, el sistema identifica la respuesta como correcta o incorrecta. |
| RF-05 | El sistema debe calcular y mostrar el puntaje al terminar la partida. | Alta | Al responder todas las preguntas aparece el total de respuestas correctas y el puntaje obtenido. |
| RF-06 | El sistema debe permitir volver al menú principal desde la pantalla de resultados. | Media | Al pulsar “Volver al menú”, se muestra nuevamente el menú principal. |

### 4. Requerimientos no funcionales

| ID | Descripción | Prioridad | Criterio de aceptación |
|---|---|---|---|
| RNF-01 | La interfaz debe ser clara y fácil de utilizar. | Alta | Los botones y textos principales se distinguen y pueden identificarse sin instrucciones externas. |
| RNF-02 | El sistema debe responder a la selección de una opción en un máximo de 2 segundos en un dispositivo compatible. | Media | En pruebas funcionales, la confirmación de una respuesta aparece en 2 segundos o menos. |
| RNF-03 | La interfaz debe adaptarse a pantallas de computadora y dispositivos móviles. | Media | Los elementos principales se muestran sin quedar cortados en ambos tamaños de pantalla. |

### 5. Restricciones y supuestos
- La primera versión contempla un solo jugador por partida.
- Las preguntas y respuestas forman parte de un banco previamente preparado.
- El proyecto corresponde a una propuesta académica; las funciones descritas deberán validarse durante el desarrollo.

### 6. Glosario
- **Partida:** sesión de juego desde que se inicia hasta que se muestran los resultados.
- **Categoría:** tema o materia de las preguntas.
- **Puntaje:** cantidad de puntos obtenidos por el jugador.
