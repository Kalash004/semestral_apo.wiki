# 🐦 Flappy Bird with Multiplayer - Programmer's Manual

### **File structure:**

[main.c](#mainc)

[game.c](#gamec)

[peripherals.c](#peripheralsc)

[stats.c](#statsc)

[img.c](#imgc)

[graphics.c](#graphicsc)

[header.h](#headerh)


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

* Single-player
* Multiplayer (2–3 players)
* View statistics
* Exit game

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

#### **Key Structures and Types**

###### `options_t`

Used in menu logic. Holds the selected game mode.

---
## `game.c`

#### **Overview**

This module implements the core gameplay loop, physics, collision detection, and pipe management for the game supporting up to three players using knobs (RED, GREEN, BLUE). It manages player states, scoring, and game restart logic.

#### **Key Structures and Types**

###### `GameObject_t`

Represents a game object such as a player or a pipe. Fields used:

* `x`, `y`: Position
* `acceleration_x`: Used for simulating vertical movement
* `health`: Used to track player’s alive/dead state
* `score`: Player's current score
* `img`: Image (PPM converted to an array of RGB565 values) representing the object
* `knob_id`: Identifier for input source (0 = Blue, 1 = Green, 2 = Red)
* `debounce`: Helps handle knob click debouncing


#### **Function Reference**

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

#### **Used constants**

* `GAP`: Vertical space between top and bottom pipes
* `GRAVITY_FORCE`: Constant force pulling player downward
* `JUMP_FORCE`: Value added to acceleration when player jumps
* `JUMP_PER_FRAME`: Damping applied during upward motion
* Pipe presets: Handling pipe positioning (e.g. `PIPE_RIGHTMOST_POSITION` -> pipes return there when the left border is reached), shifts during refreshing, pipe location where +1 score gets added

---

## `peripherals.c`

#### **Overview**

This module provides functions to read the state of rotary knobs and LED lights. It supports detecting knob rotation and clicks with debouncing, and allows setting colors on two RGB LEDs.

#### **Function Reference**

###### `int get_knob_rotation()`

Reads the current rotation position of the rotary knobs by accessing SPI register values. Returns:

* `1` if the knob has rotated clockwise
* `-1` if rotated counterclockwise
* `0` if no significant rotation detected (accounts for jitter)

This function uses a static variable to track the previous knob position and calculates the rotation difference.

###### `int get_knob_click(int knob_num, int *debounce)`

Detects if a specific knob button (`knob_num` = 0,1,2) has been clicked. Implements debouncing logic using a pointer to an external debounce flag:

* Returns `1` on a valid click
* Returns `0` otherwise

If the knob number is out of range (<0 or >2), it returns 0 immediately.

###### `void led_draw(int led_num, uint32_t color)`

Sets the color of the RGB LED identified by `led_num` (0 or 1). The color is given as a 24-bit value (e.g., 0xRRGGBB) written directly to the corresponding SPI register controlling the LEDs.

---

## `stats.c`

#### **Overview**

This module handles reading and writing player statistics to a file. It supports retrieving the highest score, last single player score, and last multiplayer scores, and saving updated statistics after each game session.

#### **Function Reference**

###### `void get_stats_from_file()`

Reads the statistics from `stats.txt` and displays them on screen by calling `add_text_to_buffer()`:

* Highest player score
* Last single player score
* Last multiplayer scores for Red, Green, and Blue players

Reports errors if the file cannot be opened or data cannot be read.


###### `int get_highest_score()`

Reads and returns the highest player score from the statistics file. Also displays it using `add_text_to_buffer()`. Prints an error message if reading fails.


###### `void save_stats_to_file(unsigned int highest_players_score, int flag, unsigned int last_game_score[3], unsigned int last_single_game_score)`

Saves player statistics to the file based on the mode defined by `flag`:

* `flag == 0`: Save only the highest player score
* `flag == 1`: Save highest player score and last single player score
* Other: Save highest player score and the last multiplayer scores for Red, Green, and Blue players

Opens the file in read/write mode (`r+`). If the file cannot be opened, prints an error message. Ensures data is flushed after writing.


### **Used constants**

* `PATH`: Base file path prefix for stats file location

---

## `img.c`

#### **Overview**

This module provides functionality to load PPM (P6) images from disk into a structured format and convert pixel RGB values to 16-bit RGB565 hexadecimal format suitable for display.

#### **Key Structures and Types**

###### `Pixel`

Represents a single pixel with 8-bit red, green, and blue components.

###### `Img`

Represents an image containing:

* `w`, `h`: Image width and height
* `data`: Pointer to an array of `Pixel` structs storing raw image data

#### **Function Reference**

###### `uint32_t convert_rgb_to_hexa(Pixel rgb)`

Converts a 24-bit RGB pixel to 16-bit RGB565 format:

* Extracts red (5 bits), green (6 bits), and blue (5 bits) from the pixel
* Combines them into a single 16-bit hex value used by the display hardware

###### `Img* ppm_load_image(char *path)`

Loads a PPM (P6) image from a file and returns a pointer to a newly allocated `Img` struct:

* Opens the image file in binary mode
* Verifies the file is in P6 format
* Skips optional comment lines starting with `#`
* Reads image dimensions and maximum RGB value
* Allocates memory for the pixel data
* Reads raw pixel data into the `data` buffer

---

## `graphics.c`

#### Overview

This module provides functions for rendering images, text, and UI elements into a framebuffer (`origin_fb`) representing a 480x320 pixel display. It supports drawing pixels, scaled pixels, characters with different fonts (fixed and variable width), and menus. The framebuffer content can then be pushed to the physical LCD device (`origin_lcd`). It handles transparency, highlighting, and basic UI interactions for a game interface.

#### Function Reference


###### `void write_img_to_buffer(Img* img, int x_pos, int y_pos)`

Draws an image into the framebuffer at the specified position. Pixels that lie outside the screen bounds or have the transparent color code (17289) are skipped to ensure correct rendering.

###### `void draw_pixel(int x, int y, unsigned short color)`

Sets a single pixel in the framebuffer to the given color if the coordinates are within screen bounds.

###### `void draw_pixel_big(int x, int y, unsigned short color, int scale)`

Draws a scaled square “pixel” of dimensions `scale x scale` by repeatedly calling `draw_pixel`.

###### `int draw_changing_width_char(int x_pos, int y_pos, char ch, int highlighted, int scale, font_descriptor_t *fdes)`

Draws a variable-width character at the given position with optional highlighting and scaling applied. The function returns the pixel width that the drawn character occupies.

###### `int draw_sparse_char(int x_pos, int y_pos, char ch, int highlighted, int scale, font_descriptor_t *font)`

Draws a fixed-width sparse font character with highlighting and scaling options. Returns the pixel width occupied by the character.

###### `void draw_font(unsigned int x_pos, unsigned int y_pos, int size, char *str, int highlighted, int font_style)`

Renders a string of text starting at the specified position, using the chosen font style and highlighting parameters.

###### `void draw_buffer()`

Transfers the current framebuffer content to the physical LCD device by issuing `parlcd_write_*` commands.

###### `void draw_menu_bars(int highlighted, int x, int y, int padding)`

Draws a vertical menu consisting of the items “Single Player,” “Multi Player,” “Stats,” and “Exit,” with the item indexed by `highlighted` visually highlighted.

###### `void draw_stats()`

Displays the stats screen using a background image and waits for a knob click event before exiting.

###### `void redraw_game_multiplayer(int player_count, GameObject_t **player_arr, int isPlaying)`

Redraws the multiplayer game scene, including players, pipes, and scores based on the current game state.

###### `void add_text_to_buffer(char *pattern, int x, int y, ...)`

Formats a string using `printf`-style formatting and draws the resulting text into the framebuffer.

###### `int char_width(int ch, font_descriptor_t *font)`

Returns the pixel width of a specified character when rendered in the given font.

**Used Constants**

* Transparent color code: `17289`
* LCD command code for data writing: `0x2c`
* Highlight colors (e.g., subtle gray `0xd71c`, background blue `0x7639`, white `0xffff`, black `0x0`)
* `SCREEN_WIDTH` = 480
* `SCREEN_HEIGHT` = 320
* Font styles: `SAME_WIDTH_FONT` for rom8x16, `CHANGING_WIDTH_FONT` for prop14x16
---

### Other used global variables
Great question! Here’s how these variables fit into the context of your previous files and overall project:

* `membase` → access to hardware registers (knobs, LEDs)
* `origin_fb` → in-memory framebuffer used to hold pixel data that are then displayed using `draw_buffer`
* `origin_lcd` → pointer/interface to the LCD device for hardware control

---

## `header.h`

#### Overview

This module provides necessary definitions and strctures that are used in multiple functions.
Structures available:
* [`GameObject_t`](#birdc)
* [`Pixel`](#imgc)
* [`Img`](#imgc)
* [`options_t`](#mainc)