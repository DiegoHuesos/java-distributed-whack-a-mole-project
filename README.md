# ProyectoAlpha · Get the Doge!

A multiplayer whack-a-mole-style game with a Java Swing client. Diego Hernández Delgado and Jesús García Moreno built it for the Distributed Systems course taught by Dr. Octavio Gutiérrez García at ITAM.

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
git clone https://github.com/DiegoHuesos/java-multiplayer-whack-a-mole-project.git
Set-Location java-multiplayer-whack-a-mole-project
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
Set-Location 'C:\path\to\java-multiplayer-whack-a-mole-project'
$classes = Join-Path $env:TEMP 'proyecto-alpha-classes'
java '-Djava.net.preferIPv4Stack=true' -cp "$classes;src" cliente.GameFrame
```

Enter a player name and click the target when it appears. Close the client and press **Ctrl+C** in the server window when finished.

In a clean-clone test on Windows with JDK 8, the client registered once, received a target over UDP multicast, and got a score of `1` over TCP after submitting a hit.

## Related version

[ProyectoAlphaRuben](https://github.com/DiegoHuesos/java-distributed-systems-coursework/tree/master/ProyectoAlphaRuben) contains the *¡Pégale al virus!* variant and its load-test results. It uses a different RMI service name, so pair each client with its own server.
