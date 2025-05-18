## 🐦 Flappy Bird with Multiplayer - Programmer's Manual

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
