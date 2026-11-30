# Local Pokémon Showdown Simulator

## Overview
A local 3v3 turn-based battle game inspired by Pokémon Showdown, built in Python using the Turtle graphics module. Players face off against a CPU opponent using a roster that includes Garchomp, Greninja, Mimikyu, Pidgeot, Scyther, and Shiny Groudon. The goal was to build a full event-driven game with team previews, combat math, and win/loss handling—without relying on a full game engine like Pygame.

![Battle Screen Screenshot](images/battle-screen.png)
*In-game battle UI showing color-coded move buttons, HP tracking, and front/back sprites.*

## How It Works
* **UI & Event Handling:** Built separate screens for the main menu, a type-matchup information page, team preview, battle view, switch menu, and a Play Again reset loop.
* **Combat & Type Logic:** Implemented a type-effectiveness chart that calculates damage multipliers and displays pop-up messages when moves are super effective or resisted.
* **CPU Opponent:** Added automated enemy turns with a short delay for readability and a 15% chance for the CPU to switch Pokémon strategically.
* **Custom Assets:** Converted and scaled separate front- and back-facing `.gif` pixel sprites (since Turtle graphics requires `.gif` files) alongside a custom battle background.

## Bugs Fixed & Challenges
* **Post-Faint Turn Skipping:** Early on, switching in a new Pokémon after one fainted caused the player or CPU to lose their next attack. I separated forced faint-switches from voluntary switches so forced switches allow an immediate next turn, while voluntary switches trigger a 1.5-second delay before the opponent counterattacks.
* **Missing Sprite Rendering:** Fixed a bug where Scyther didn't appear on the team preview screen by correcting the sprite-orientation flag (`use_back=False`) during preview setup, and resolved a broken file path for Garchomp's back sprite.
* **UI Alignment:** Reworked button hitboxes and text-box coordinates so attack buttons, switch options, and damage pop-ups stayed aligned across screen transitions.

## Video Demo
