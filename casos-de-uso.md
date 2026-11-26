# Diagrama de casos de uso

```mermaid
flowchart LR
    J[Jugador]
    subgraph Sistema["Reto del Saber"]
      UC1((Iniciar partida))
      UC2((Seleccionar categoría))
      UC3((Responder pregunta))
      UC4((Consultar resultado))
      UC5((Volver al menú))
      UC6((Calcular puntaje))
    end
    J --> UC1
    J --> UC2
    J --> UC3
    J --> UC4
    J --> UC5
    UC4 -. incluye .-> UC6
```

**Descripción:** El jugador inicia una partida, selecciona una categoría, responde las preguntas y consulta el resultado. Al terminar puede regresar al menú principal.
