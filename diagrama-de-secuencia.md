# Diagrama de secuencia — Responder una pregunta

```mermaid
sequenceDiagram
    actor Jugador
    participant UI as Interfaz del juego
    participant P as Partida
    participant Q as Pregunta
    Jugador->>UI: Selecciona una opción
    UI->>P: registrarRespuesta(opción)
    P->>Q: verificarRespuesta(opción)
    Q-->>P: Correcta / Incorrecta
    P->>P: Actualizar puntaje
    P-->>UI: Resultado de la respuesta
    UI-->>Jugador: Mostrar retroalimentación
    Note over Jugador,UI: Se repite hasta responder todas las preguntas
    UI-->>Jugador: Mostrar resultado final
```

**Escenario principal:** El jugador selecciona una opción; el sistema valida la respuesta, actualiza el puntaje y muestra retroalimentación. Al completar las preguntas, presenta el resultado final.
