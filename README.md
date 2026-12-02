
# 🐍 Snake Game

A classic Snake game built using **C++** and the **raylib** graphics library. This project was developed as a student programming project to explore game development concepts, object-oriented programming, vectors, collision detection, and real-time input handling.

## 🎮 Overview

Control a snake as it moves around a grid, collecting fruit to grow longer. Avoid hitting the walls or colliding with your own body!

<img width="792" height="788" alt="SnakeBoi" src="https://github.com/user-attachments/assets/d2e4fc18-21b6-4782-91d8-45fc34dae1e2" />

The game features a simple grid-based design, keyboard controls, pause and restart functionality, and a special movement mode that activates as you collect fruit.

## ✨ Features

- **Grid-Based Movement:** The snake moves one tile at a time across a structured grid.
- **Fruit Collection:** Collect fruit to grow the snake and increase your score.
- **Collision Detection:** The game ends when the snake hits a wall or its own body.
- **Pause System:** Pause and resume gameplay at any time.
- **Restart Functionality:** Restart the game after a game-over screen.
- **Special Movement Mode:** Every 10 fruits collected, the snake temporarily enters an automatic movement mode for 10 seconds.
- **Visual Grid:** A grid layout helps organize movement and gameplay.
- **Path Visualization:** Hold `C` to display a visual path from the snake's head toward the fruit.

## 🕹️ Controls

| Key | Action |
|:---:|---|
| `↑` | Move Up |
| `↓` | Move Down |
| `←` | Move Left |
| `→` | Move Right |
| `P` | Pause / Resume |
| `R` | Restart Game |
| `C` (Hold) | Display path to fruit |
| `ESC` | Close Game |

## 🛠️ Built With

- **C++** – Core programming language.
- **[raylib](https://www.raylib.com/)** – Graphics, keyboard input, drawing, and game window management.
- **raymath** – Vector operations and mathematical utilities.
- **Standard C++ Library** – Uses `std::vector`, `std::tuple`, and `std::string`.

## 📂 Project Structure

The project is organized around a `Snake` class that handles the game's logic and rendering.

```text
Snake-Game/
│
├── Snake.h       # Snake class, variables, structures, and function declarations
├── Snake.cpp     # Game logic, rendering, movement, and collision detection
├── main.cpp      # Program entry point (if applicable)
└── README.md     # Project documentation
```

> **Note:** Adjust the file structure above to match your actual repository.

## 🚀 Getting Started

### Prerequisites

Before running the project, make sure you have:

- A C++ compiler (GCC, Clang, or MSVC).
- [raylib](https://www.raylib.com/) installed and configured.
- A development environment such as Visual Studio, VS Code, or CLion.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Gudeyori/SnakeGame_V1.git
   ```

2. Navigate into the project directory:

   ```bash
   cd SnakeGame_V1
   ```

3. Configure raylib in your development environment.

4. Compile the project, linking against raylib and its required dependencies.

5. Run the compiled executable.

> **Note:** Compilation commands depend on your operating system and how raylib is installed.

## ⚙️ How It Works

The game is built around a `Snake` class, which manages the player, fruit, grid, movement, and game states.

### Game Initialization

The `Start()` function initializes the grid, creates the snake at a random position, and spawns the first fruit.

### Movement System

The snake moves in fixed intervals using a grid-based movement system. Its direction is controlled by changing its velocity vector.

The snake's body follows its head by updating each body segment to the previous segment's position.

### Fruit and Growth

When the snake collects fruit:

- The fruit counter increases.
- A new body segment is added.
- A new fruit spawns at a random grid position.
- The fruit changes appearance periodically.

### Collision Detection

The `OutOfBounds()` function checks whether the snake has reached the edge of the playable area.

The game also checks whether the snake's head overlaps with any of its body segments.

### Special Movement Mode

After every 10 fruits collected, the game activates a temporary automatic movement mode. During this mode, the snake attempts to navigate toward the fruit without manual directional input.

### Game States

The game supports three main states:

- **Playing:** Normal gameplay and movement.
- **Paused:** Gameplay is temporarily stopped.
- **Game Over:** Displayed when the snake collides with a wall or itself.

## 📚 What I Learned

This project provided an opportunity to practice several programming and game development concepts:

- Object-oriented programming using classes and structures.
- Working with `std::vector` to manage dynamic game objects.
- Using `Vector2` for position and movement calculations.
- Implementing grid-based movement.
- Handling keyboard input with raylib.
- Detecting collisions between game objects.
- Managing game states such as playing, paused, and game over.
- Using frame counters and elapsed time to control game events.
- Separating game initialization, updates, and rendering into different functions.

## 🔮 Future Improvements

Some ideas for future development include:

- Add a scoring display during gameplay.
- Implement increasing difficulty as the snake grows.
- Add sound effects and background music.
- Add a main menu and difficulty selection.
- Improve the automatic movement algorithm.
- Add a high-score system.
- Add a game-over statistics screen.

## 👨‍💻 Author

Created as a student programming project.

---

**Thanks for checking out my Snake Game!** 🐍
