# Knight Game

https://github.com/user-attachments/assets/6bafedf5-2a4c-4bb8-8bb1-9cba66e1723c

A small 2D platform game built with Godot 4. Explore a tiled level, collect coins, and avoid slime enemies and hazards.

## Features

- Side-scrolling 2D platform movement
- Idle, run, and jump animations
- Collectible coins with a live score counter
- Patrolling slime enemies
- Moving platforms
- Fall zones and timed respawning
- Background music and sound effects

## Controls

| Action | Key |
| --- | --- |
| Move left | `A` or Left Arrow |
| Move right | `D` or Right Arrow |
| Jump | `Space` |

## Requirements

- [Godot Engine 4.7](https://godotengine.org/download/) or a compatible Godot 4 release

## Run the Game

1. Clone or download this repository.
2. Open Godot Engine.
3. Select **Import** and choose `project.godot`.
4. Press **F6** or use **Run Current Scene** to start the game.

## Export

The project includes a Windows Desktop export preset named **Windows Desktop**. Open **Project > Export**, select the preset, choose an export template, and export the game.

The preset is configured to produce `FIRST_GAME.exe` in the parent directory.

## Project Structure

```text
assets/
  fonts/       Pixel font files
  music/       Background music
  sounds/      Coin, jump, hurt, and other sound effects
  sprites/     Character, coin, slime, platform, and tile textures
scenes/
  game.tscn    Main game level
  player.tscn  Player scene
  coin.tscn    Collectible coin
  slime.tscn   Patrolling enemy
scripts/       Gameplay scripts
project.godot  Godot project configuration
```
