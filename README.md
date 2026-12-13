# 7 Wonders Duel — C++17 Electronic Edition

A console-based, two-player C++17 implementation of the strategy board game **7 Wonders Duel**, supporting both **PvP** (local two-player) and **PvE** (AI decision-making) modes.

## Architecture & Design

The project is structured using **MVC (Model-View-Controller)** and **Factory** design patterns with Object-Oriented Programming (OOP) principles to decouple game rules from console rendering:

```text
src/
├── main.cpp       # Application entry point
├── Types.h        # Shared enums, constants, and domain types
├── core/          # Core game-flow controller, turn progression, and victory conditions (military, science, civilian)
├── cards/         # Card definitions, age decks, wonders, and factory instantiation
├── player/        # Player state, resources, economy, and AI decision logic
└── view/          # Console UI rendering and input handling
```

## Build & Run

**Prerequisites**: CMake >= 3.10 and a C++17-compatible compiler (`g++`, `clang++`, or MSVC).

```bash
mkdir build && cd build
cmake ..
cmake --build .
./7WondersDuel
```

On Windows, you can also run `build.bat`.
