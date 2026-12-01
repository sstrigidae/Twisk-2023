# Twisk

A visual editor and simulator for client flows. You draw a "world" made of activities and ticket counters, Twisk turns it into C code, compiles it into a shared library and runs a multi-process simulation that is animated live in the JavaFX interface.

## Features

- Graphical editor: entry, exit, activities (duration with a random delta), restricted activities and counters with a limited number of tokens, linked by arcs.
- Validation of the world before running: entry and exit checks, loop detection, alerts instead of crashes.
- Code generation: the graphical model is converted into a simulation model, which generates C client code using `delai`, `entrer`, `transfert` and semaphore primitives (`P` / `V`).
- Native execution: generated code is compiled with `gcc` into `libTwisk.so`, loaded through JNI with a custom class loader, and run in background threads.
- Live animation of client positions, configurable number of clients, editing locked while a simulation runs.

## Architecture

```
src/main/java/twisk/
  mondeIG/      graphical model (what the user draws)
  monde/        simulation model and C code generation
  simulation/   native simulation, client management
  outils/       KitC (compile and load), class loader, threads
  vues/         JavaFX views (observer pattern)
src/main/ressources/codeC/   C runtime and JNI header
src/tests/                   JUnit 5 tests
src/UML/twiskUML.puml        class diagram
```

## Stack

Java, JavaFX, JUnit 5, C (POSIX semaphores, shared libraries, JNI), gcc, PlantUML. Linux only.

## Running it

Open the project in IntelliJ IDEA with JavaFX configured and run `twisk.MainTwisk`. `gcc` must be available, since the simulation is compiled at runtime.

## Authors

[Denys Shcherba](https://github.com/sstrigidae) and [Ivan Osadtsiv](https://github.com/noyorez), Université de Lorraine, 2024.
