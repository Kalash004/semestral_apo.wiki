## 🐦 Flappy Bird with Multiplayer - Programmer's Manual

---

## `main.c`

### **Overview**

This module manages the initialization of game assets, input device setup, image loading, pipe configuration, and the game’s main loop. It includes logic for both single-player and multiplayer modes and handles main menu navigation via rotary knobs and clicks.

### **Function Reference**

###### `int main(int argc, char *argv[])`

Main entry point of the program. Locks execution using `serialize()`, runs the `program()` function, and then unlocks with `serialize_unlock()`.

###### `void serialize()`

Ensures that only one instance of the application is running at a time. If locked, prints a message and waits.

###### `void program()`

Initializes framebuffer, LED, and game assets (images, pipes, and player data). Enters an infinite loop which displays the main menu and handles game mode selection:

* **Single-player**
* **Multiplayer (2–3 players)**
* **View statistics**

###### `void add_to_player_arr(GameObject_t **player_arr, Img *bird_img, int knob_id, int x, int y, int player_count)`

Helper function to initialize a player in the array with an image, knob input ID, and position. Used during player selection.

###### `void choose_singleplayer_knob(GameObject_t **player_arr)`

Displays background and waits for the player to press one of the knobs (RED, GREEN, BLUE). Based on the knob pressed, assigns the corresponding bird image and player data. LED confirms selection.

###### `int choose_player_knobs(GameObject_t **player_arr)`

Waits for 2–3 players to press knobs. Each knob click is associated with a bird color and initializes one player in the array. Redraws screen to show players as they join. Returns total player count.

###### `void main_menu(options_t *opts, void *lcd)`

Displays the main menu using framebuffer and large fonts. Allows navigation via knob rotation and selection via click. Options:

* Single-player
* Multiplayer
* Statistics
* Exit

Sets the appropriate `opts->game_mode` field for use in `program()`.

###### `void exit_game()`

Clears the framebuffer and exits the game. (Optional: saving game stats can be added here.)

## **Key Structures and Types**

###### `options_t`

Used in menu logic. Holds the selected game mode.

---
## `game.c`

### **Overview**

This module implements the core gameplay loop, physics, collision detection, and pipe management for a Flappy Bird-style game supporting up to three players using knobs (RED, GREEN, BLUE). It manages player states, scoring, and game restart logic.

### **Key Structures and Types**

###### `GameObject_t`

Represents a game object such as a player or a pipe. Fields used:

* `x`, `y`: Position
* `acceleration_x`: Used for simulating vertical movement
* `health`: Used to track player’s alive/dead state
* `score`: Player's current score
* `img`: Image (PPM converted to an array of RGB565 values) representing the object
* `knob_id`: Identifier for input source (0 = Blue, 1 = Green, 2 = Red)
* `debounce`: Helps handle knob click debouncing


### **Function Reference**

###### `void restart_game_objects_multi(int player_count, GameObject_t **player_object_arr)`

Resets all players and pipes to initial positions. Initializes health, position, and score for each game object/bird.

###### `void restart_pipes()`

Initializes the position and image data of the three top and three bottom pipes spaced horizontally.

###### `void physics(GameObject_t *player_obj)`

Applies gravity and movement damping to simulate flight physics. Updates `y` based on `acceleration_x`.

###### `void update_pipes()`

Moves the pipes leftward each frame. When off-screen, pipes are repositioned to the right with a random vertical gap.

###### `void add_multiplayer_score(GameObject_t **player_object_arr, int player_count)`

Displays the scores of all players by knob color (Blue, Green, Red) on the screen.

###### `void play(int player_count, GameObject_t **player_object_arr)`

Main game loop:

* Resets objects
* Waits for any player to start
* Processes input, updates physics, collision, and score
* Ends game when all players die
* Calls `process_stats()` to save scores to the stats text file

###### `void process_stats(GameObject_t **player_object_arr, int player_count)`

Determines the highest score and saves stats to a file. In multiplayer, sends per-player scores.

###### `void get_start_click()`

Blocks execution until one of the knobs (Red, Green, Blue) is clicked.

###### `int check_player_lost(GameObject_t player_obj)`

Wrapper for `check_hitbox_hit()`. Returns:

* `-1`: player lost (collision or out of bounds)
* `0`: no collision
* `1`: passed a pipe (score +1)

###### `int check_hitbox_hit(GameObject_t player)`

Performs hitbox detection:

* Checks vertical bounds (off screen)
* Checks pipe collision (top and bottom)
* Also returns 1 if the player successfully passes a pipe

### **Used constants**

* `GAP`: Vertical space between top and bottom pipes
* `GRAVITY_FORCE`: Constant force pulling player downward
* `JUMP_FORCE`: Value added to acceleration when player jumps
* `JUMP_PER_FRAME`: Damping applied during upward motion

---
