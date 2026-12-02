# Escape Room: El Templo Sith

Juego de escape por consola desarrollado en **Java** como proyecto del ciclo de Desarrollo de Aplicaciones Multiplataforma (DAM). El jugador recorre las salas de un templo, resuelve desafíos y gestiona su energía para escapar. Cada partida se guarda en varios sistemas de persistencia y el ranking final se muestra en una ventana gráfica.

## Funcionalidades

- **Mapa de salas conectadas**: el jugador se mueve entre el corredor, la cámara del oráculo, la sala de entrenamiento, los archivos y la cámara final.
- **Desafíos y minijuegos**: tres en raya contra un droide, adivinar la palabra, el oráculo, la encrucijada y el artefacto.
- **Inventario y objetos** que el jugador puede recoger y usar.
- **Sistema de energía**: si se agota, salta una excepción propia (`FuerzaAgotadaException`) y la partida termina.
- **Ranking de jugadores** en una ventana Swing que lee los datos de MySQL.

## Tecnologías y conceptos aplicados

| Área | Qué se usa |
|---|---|
| Lenguaje | Java |
| POO | Clases abstractas (`Desafio`), interfaces (`Jugable`), herencia, polimorfismo y excepciones personalizadas |
| Ficheros | Historial de partidas en texto (`BufferedWriter` / `BufferedReader`) |
| Serialización | Guardado y lectura del estado del jugador con `ObjectOutputStream` / `ObjectInputStream` |
| Base de datos relacional | MySQL con JDBC y patrón **DAO** (`JugadorDAO`, `ConexionBD`) |
| Base de datos orientada a objetos | **JPA** con ObjectDB (`EntityManager`, transacciones y consultas JPQL) |
| Interfaz gráfica | Java Swing (`JFrame`, `JTable`) para el ranking |

## Estructura

```
Joselyn_Tello_escaperoom/
├── src/
│   ├── MainJuego.java          # Punto de entrada y flujo de la partida
│   ├── Sala.java, Jugador.java, Inventario.java, Item.java ...
│   ├── Desafio.java + desafíos (TresEnRaya, AdivinaPalabra, DesafioOraculo ...)
│   ├── EscritorPartida / LectorPartida            # Ficheros de texto
│   ├── SerializadorPartida / DeserializadorPartida # Serialización
│   ├── VentanaRanking.java     # Ranking en Swing
│   └── persistencia/           # JDBC (MySQL) y JPA (ObjectDB)
└── escaperoom.sql              # Script de creación de la base de datos
```

## Cómo ejecutarlo

1. Crea la base de datos ejecutando `escaperoom.sql` en MySQL.
2. Revisa en `persistencia/ConexionBD.java` la URL, el puerto, el usuario y la contraseña de tu servidor MySQL.
3. Añade al proyecto el conector JDBC de MySQL y la librería de ObjectDB.
4. Crea una carpeta `ficheros/` en la raíz del proyecto (ahí se guardan el historial, el jugador serializado y la base ObjectDB).
5. Ejecuta `MainJuego.java` desde IntelliJ IDEA.

## Autora

**Joselyn Tello Zavala**, estudiante de DAM en el IES Islas Filipinas (Madrid).
[GitHub](https://github.com/joselyntellozavala)
