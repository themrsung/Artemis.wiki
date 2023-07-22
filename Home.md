# Artemis
Welcome to the Artemis wiki!

Artemis is a lightweight 3D game engine designed to minimize the development time of games.
Users with game development experience can skip directly to [Advanced Setup](https://github.com/themrsung/Artemis/wiki#advanced-setup).

## Getting Started
This section is reserved for novice developers who are relatively new to Java.

## Advanced Setup
This section is written for advanced developers who just want to get started.

Artemis has a static architecture. Every module and global variable is declared as static,
and can be accessed through static getter methods in the [main class](https://github.com/themrsung/Artemis/blob/master/src/main/java/oasis/artemis/Artemis.java).

Module information can be found [here](https://github.com/themrsung/Artemis/wiki/Modules).

Startup code is defined in `Artemis#start()`, and is automatically called when the engine is started.

The engine can be stopped by calling `Artemis#stop()` from anywhere in your code.

If you encounter any issues, feel free to contact me and I'll help you out as far as I can.

Email: themrsung@gmail.com
Discord: themrsung



