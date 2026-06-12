# Space Invader

A classic 2D arcade Space Invaders clone built using Python. Move your spaceship, fire lasers, and clear the incoming alien fleet before they overrun your ship.

## How It Works

- **Gameplay Loop**: A continuous event loop running at the heart of the game, managing player inputs, movement, collisions, and screen rendering.
- **Player Ship**: Positioned at the bottom of an 800x600 screen, restricted to horizontal movement.
- **Enemies**: Six aliens bounce back and forth horizontally. Every time they hit a screen boundary, they drop lower.
- **Shooting & Collisions**: Pressing the spacebar fires a single bullet. The game uses a simple Euclidean distance formula to check if a laser collides with an alien.
- **Scoring**: Every successful hit plays an explosion sound, grants 1 point, and respawns the alien at a random position at the top.
- **Game Over**: If any alien drops past a Y-threshold of 440, the fleet is cleared and a "GAME OVER" screen is shown.

## Controls

* **Left Arrow** - Move spaceship left
* **Right Arrow** - Move spaceship right
* **Spacebar** - Fire laser

## Built With

* **Python 3** - Programming language.
* **Pygame** - Library for handling graphics, window management, and inputs.
* **Pygame Mixer** - For loading and playing background music and sound effects (lasers and explosions).
* **Python Standard Libraries (`math`, `random`)** - Used for collision distance calculations and random enemy positioning.
