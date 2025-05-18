## 🐦 Flappy Bird with Multiplayer - User Manual

### 🎮 Brief Description

The classic arcade game **Flappy Bird** ([more details here](https://en.wikipedia.org/wiki/Flappy_Bird)) extended with a multiplayer mode. Two players compete to fly the longest distance. Each player controls their character using their own knob on the board.

### 🏁 Launching And Exiting The App

**To Launch The App:**

* Clone the git repository and go to `mzapo_template` folder. 
* Load the necessary data by executing a `make init` command.
* Finally, load the game by entering a `make run` command.

**To Exit The App:**

* Press the Exit button in main menu to safely exit the app.

### 🕹️ Main Menu

After launching the game, you are presented with the main menu, where you can proceed clicking any of the action buttons.

**Available Buttons:**

* Singleplayer: play alone
* Multiplayer: compete in a pair
* Stats: view highest reached score and last game scores
* Exit: turn off the game

**Controls:**

* Red knob press: select options (Singleplayer / Multiplayer / Stats / Exit)
* Red knob turn: navigate through buttons

### 🧍 Singleplayer Mode

At first, a player choose their bird by pressing different knobs. For example, a player chooses blue bird and presses the blue knob.

To start the game, press one of the previously chosen/playing knobs (from the example, the blue knob) once again. You will then appear on a start line and a green LED light will inform you that you can now start the game.

After entering the game, 1 second is given to prepare for the game. Green LED light will inform you that you can now start the game. You can then start the game by pressing the previously chosen knob.

Each chosen knob press makes the bird fly upwards. If no input is given, the bird will fall down. Your score is displayed and updated continuously during the game.
The game ends when the bird hits an obstacle or the edge of the screen. The score is saved and you proceed to the main menu.

**Controls:**

* Red/blue/green knob press (bird choosing process): choose a bird to play with, when pressed for the second time: prepare for the start
* Chosen (red/blue/green) knob press (on a starting line): start the game
* Chosen (red/blue/green) knob press (during the game): fly upwards

**LED indication:**

* Green light: shows that you can start a game

### 🤼 Multiplayer Mode

The gameplay is the same as in singleplayer, but two to three players play at the same time. Each player controls one bird with their own button.

At first, at least two players should choose their bird by pressing different knobs. For example, first player chooses red bird by clicking on a red knob, second player chooses blue bird and presses the blue knob.

To start the game, press one of the previously chosen/playing knobs (from the example, the red or the blue knob) once again. You will then appear on a start line and a green LED light will inform you that you can now start the game.

You can then start the game by pressing any of the playing knobs.

Each player's bird corresponds with their knob colour.
Each knob press makes the respective bird fly upwards. If no input is given, the bird will fall down. Your score is displayed and updated continuously during the game.
The game ends when the last bird alive hits an obstacle or the edge of the screen. The score is saved and you proceed to the main menu.

**Controls:**

* Red/blue/green knob press (bird choosing process): choose a bird to play with, when pressed for the second time: prepare for the start
* Chosen (red/blue/green) knobs press (on a starting line): start the game
* Chosen (red/blue/green) knobs press (during the game): fly upwards

**LED indication:**

* Green light (appears after second active knob press): shows that you can start a game

### 📊 Stats

* Highest reached score in both single- and multiplayer (all scores are only counted since the `make init` command is made, earlier scores aren't available)
* Last single player game score
* Last multi player game score
* Press a red knob to leave the stats page.

**Controls:**

* Red knob press: return to main menu

