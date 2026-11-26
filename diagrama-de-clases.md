# Diagrama de clases

```mermaid
classDiagram
    class Jugador {
      +String nombre
      +iniciarPartida()
      +consultarResultado()
    }
    class Partida {
      +int puntaje
      +int preguntaActual
      +iniciar()
      +registrarRespuesta()
      +calcularPuntaje()
      +finalizar()
    }
    class Pregunta {
      +String enunciado
      +String categoria
      +String respuestaCorrecta
      +obtenerOpciones()
      +verificarRespuesta(opcion)
    }
    class Respuesta {
      +String opcionElegida
      +Boolean esCorrecta
    }
    class Resultado {
      +int aciertos
      +int totalPreguntas
      +int puntajeFinal
      +mostrar()
    }
    Jugador "1" --> "0..*" Partida
    Partida "1" --> "1..*" Pregunta
    Pregunta "1" --> "0..*" Respuesta
    Partida "1" --> "1" Resultado
```

**Descripción:** Jugador inicia partidas. Cada partida utiliza preguntas, registra respuestas y genera un resultado con el puntaje final.
