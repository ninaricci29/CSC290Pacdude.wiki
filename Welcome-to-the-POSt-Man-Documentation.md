# Documentation for POSt-Man:

## Table of Contents
- [Project Directory Structure](https://github.com/itsninaricci29/CSC290Pacdude#Project-Directory-Structure)
- [Major Classes & Methods](https://github.com/itsninaricci29/CSC290Pacdude#Major-Classes-&-Methods)
- [How to Extend the game](https://github.com/itsninaricci29/CSC290Pacdude#How-to-Extend-the-game)


## Project Directory Structure:
* `Main.py`
   * Python code file which executes the entire game
* `Game.py`
   * Python code file which contains all the information regarding the different game states, Actor objects, and more
* `actor.py`
   * Python code file containing the main Actor class
* `Ghost.py`
   * Python code file containing the Ghost class
* `player.py`
   * Python code file containing the Player class
* `Barrier.py`
   * Python code file containing the Barrier class 
* `Food.py`
   * Python code file containing the Food class
* `Sprites`
   * Folder that contains all the character Sprites that were used in the game
* `Map.txt`
   * A text file that contains the characters, `x`, `o`, `g`, `p` to represent the current game screen

## Major Classes and Methods

### Main Class
* Runs the entire game by running the `execute` method on a specific `Game` object

### Game Class
* Contains all details about the various game states. This class initializes the game screen, as well as updates the screen, and keeps tracks of the different Actors on the Game screen. 
   * `set_player`: Sets the player to the given POSt-man player
   * `remove_cgpa`: After a CGPA point has been acquired, it gets removed from the screen 
   * `execute`: Runs the main game loop inside which the game asks for User Input via the keyboard arrow keys
   * `is_game_over`: Determines if the game is over, by checking if POSt-man dies or has accumulated enough CGPA points.

### actor Class
* Represents the game's different actors and includes any attributes/methods that every actor in the game must have.
* Different types of Actors are represented as the following subclasses:
   * `player`:
      * `is_dead`: Returns whether the player is dead or not
      * `move`: Moves the player across the game screen depending on valid user input  
   * `Ghost`:
      * `chase_pacman`: Moves the ghost actor across the screen in the direction of the player
   * `Food` and `Barrier`:

## How to extend the game
We would love it if you would like to extend or add new features to our game. Here are some possibilities:

### Option 1: Customize the number of ghosts and their positions
* You can add or remove the number of ghosts in the current game by editing the `Map.txt` file. If you would like to add more ghosts, simply replace a different character with the character `g`, and vice versa to remove ghosts.

### Option 2: Customize the Player's number of lives
* You can customize the number of lives that the Player has by changing the `num_lives` attribute in the player class.
    


 





