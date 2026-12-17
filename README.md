# ProyectoAlpha · Get the Doge!

A multiplayer whack-a-mole-style game with a Java Swing client. Diego Hernández Delgado and Jesús García Moreno built it for the Distributed Systems course taught by Dr. Octavio Gutiérrez García at ITAM.

## Screenshots

![Player registration dialog with a name field and a rocket illustration](docs/screenshots/player-registration.png)

![Player 1 with one point and a new Doge target on the game board](docs/screenshots/gameplay.png)

## Technologies and architecture

The game runs as separate client and server processes. Each client renders its own game window. The server tracks players, target positions, and scores, and shares game events with the clients over the network. The local setup runs both processes on one machine.

- **Java Swing** is Java's desktop UI toolkit. It renders the game board, player name prompt, and score display.
- **Java RMI (Remote Method Invocation)** lets a Java process call methods on an object in another JVM. The client looks up the registration service in the RMI registry, then calls it to register and discover the TCP and multicast endpoints.
- **TCP (Transmission Control Protocol)** provides a reliable, ordered connection. Each client uses its connection to send hits and receive score responses.
- **UDP (User Datagram Protocol) multicast** lets the server send a datagram to a group address so clients that join the group can receive it. The server uses it to announce target positions and the winner. UDP does not guarantee delivery or ordering.

```mermaid
flowchart LR
    subgraph Client["Client JVM · one per player"]
        UI["Swing game window"]
        RMIClient["RMI client"]
        TCPClient["TCP client"]
        UDPClient["Multicast listener"]

        UI -->|"Player name"| RMIClient
        UI -->|"Target clicked"| TCPClient
        TCPClient -->|"Updated score"| UI
        UDPClient -->|"Target position or winner"| UI
    end

    subgraph Server["Server JVM"]
        Registry["RMI registry · TCP 1099"]
        Registration["RegistroGame remote object"]
        TCPServer["Hit handler · TCP 7896"]
        Multicast["UDP multicast publisher"]
        Game["Shared game state"]

        Registry -->|"Publishes stub for"| Registration
        Registration -->|"Registers player and reads score"| Game
        TCPServer -->|"Checks hits and updates scores"| Game
        Game -->|"Target position and winner"| Multicast
    end

    RMIClient -->|"Looks up RegistroGame"| Registry
    RMIClient <-->|"Register and discover endpoints"| Registration
    TCPClient <-->|"Hit request and score response"| TCPServer
    Multicast -->|"239.192.0.1:6868 · one datagram to the group"| UDPClient
```

## How the game communicates

| Protocol | Role |
| --- | --- |
| Java RMI, registry on TCP `1099` | The client looks up `RegistroGame`, discovers the game endpoints, registers the player, and reads the initial score. |
| UDP multicast, `239.192.0.1:6868` | The server broadcasts each target position and announces the winner. |
| TCP, port `7896` | The client sends hits and receives its updated score from the server. |

## Run from a clean clone on Windows

Use PowerShell on a graphical Windows desktop with **JDK 8** on your PATH. Run both processes on the same machine. The client looks up the RMI registry on `localhost`, and the network must permit IPv4 multicast. The example uses legacy Java security policy files from the repository, so run both commands from its root.

In the first PowerShell window, clone the repository, compile the sources, and start the server.

```powershell
git clone https://github.com/DiegoHuesos/java-distributed-whack-a-mole-project.git
Set-Location java-distributed-whack-a-mole-project
javac -version
$classes = Join-Path $env:TEMP 'proyecto-alpha-classes'
New-Item -ItemType Directory -Force -Path $classes | Out-Null
$sources = Get-ChildItem -Path src -Recurse -Filter '*.java' |
    Select-Object -ExpandProperty FullName
javac -encoding UTF-8 -d $classes $sources
java '-Djava.net.preferIPv4Stack=true' '-Djava.rmi.server.hostname=127.0.0.1' -cp $classes servidor.Starter
```

Wait for the RMI and multicast startup messages and for `TCP esperando...`. In a second PowerShell window, go to the same repository root and start the Swing client. The classpath includes `src` so the client can load its images.

```powershell
Set-Location 'C:\path\to\java-distributed-whack-a-mole-project'
$classes = Join-Path $env:TEMP 'proyecto-alpha-classes'
java '-Djava.net.preferIPv4Stack=true' -cp "$classes;src" cliente.GameFrame
```

Enter a player name and click the target when it appears. Close the client and press **Ctrl+C** in the server window when finished.

In a clean-clone test on Windows with JDK 8, the client registered once, received a target over UDP multicast, and got a score of `1` over TCP after submitting a hit.

## Related version

[ProyectoAlphaRuben](https://github.com/DiegoHuesos/java-distributed-systems-coursework/tree/master/ProyectoAlphaRuben) contains the *¡Pégale al virus!* variant and its load-test results. It uses a different RMI service name, so pair each client with its own server.
