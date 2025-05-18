# 🐦 Flappy Bird with Multiplayer - Project Architecture & Structure 

## Project Modules

### `main.c`
- Entry point of the application.
- Handles device initialization, menu system, and game mode selection.
- Coordinates the overall flow: setup → menu → gameplay → statistics.

### `game.c`
- Core game logic: physics, collision detection, scoring, and game loop.
- Supports single-player and up to 3-player multiplayer.
- Manages game state and restart logic.

### `graphics.c`
- Responsible for rendering all visual elements into an in-memory framebuffer.
- Supports image drawing, text rendering (multiple fonts), menus, and dynamic UI updates.
- Pushes framebuffer to physical LCD via parallel commands.

### `peripherals.c`
- Interfaces with hardware input (rotary knobs) and output (RGB LEDs).
- Includes rotation detection, click debouncing, and LED color control.

### `stats.c`
- Loads and saves player statistics to a text file.
- Handles persistent storage for highest score, last scores (single & multiplayer).

### `img.c`
- Loads `.ppm` images from disk and converts them to RGB565 format for display.
- Provides `Img` and `Pixel` structures for image data manipulation.

---

## Architecture Summary

- **Input Devices**: Rotary knobs (for both rotation and click) with debounce logic.
- **Output Devices**: Parallel LCD (via framebuffer) and SPI-controlled RGB LEDs.
- **Framebuffer Rendering**: Draws all game visuals off-screen, then flushes to LCD.
- **Game Loop**: Handles physics, collisions, scoring, and state transitions.
- **File I/O**: Used for loading images and saving statistics.

---

## Execution Flow

1. `main()` → `program()`
2. Display menu (`main_menu()`)
3. Game mode selection (single/multiplayer)
4. Launch `play()` (core game loop)
5. End game → update stats → return to menu

---

## Gameplay Flow

##### 1. Startup and Initialization

* The game begins execution in the main game loop function: play(player\_count, player\_object\_arr).
* Initialization includes:

  * restart\_game\_objects\_multi() resets player positions, health (to alive), and scores.
  * restart\_pipes() reinitializes pipe positions and sets random vertical gaps between top and bottom pipes.

##### 2. Waiting for Start

* The game pauses at get\_start\_click(), which waits until any knob (Red, Green, or Blue) is clicked.
* No physics or rendering updates occur during this phase.

##### 3. Main Game Loop

The loop runs while at least one player is alive:

1. Input:

   * For each player:

     * If a knob is pressed, apply upward force (JUMP\_FORCE) to the player's acceleration.
     * Read knob rotation (if applicable).

2. Physics:

   * physics() updates the player's vertical motion using GRAVITY\_FORCE and JUMP\_PER\_FRAME damping.

3. Collision and Scoring:

   * check\_player\_lost() wraps check\_hitbox\_hit():

     * Detects collisions with pipes or screen boundaries.
     * Returns 1 if the player successfully passes a pipe (score +1).
     * Returns -1 if a hit or out-of-bounds occurs => player is marked dead (health = 0).

4. Pipes:

   * update\_pipes() moves all pipes leftward.
   * Pipes that exit the screen are recycled with a new vertical position.

5. Rendering:

   * The screen is cleared.
   * Draw the background, all pipes, and all living players.
   * Current scores are drawn for each player.

##### 4. Game Over and Stats

* Once all players have health == 0:

  * process\_stats() is called:

    * Determines highest score.
    * Logs scores to a text file (e.g., "score\_stats.txt").
    * May display scores on screen (implementation-dependent).

* After processing stats, player returns to the main menu.
