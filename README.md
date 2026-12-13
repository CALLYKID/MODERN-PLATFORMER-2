MODERN PLATFORMER PART 2(AN UPDATE OF PART 1 SERIES)
<img width="1152" height="647" alt="image" src="https://github.com/user-attachments/assets/316e1ef9-021a-4df3-b82a-8f49a611d270" />

<img width="1150" height="647" alt="image" src="https://github.com/user-attachments/assets/e2d65200-31be-427a-8861-184fe442b50d" />


Project Overview

DEMO: https://callykid.itch.io/modern-platformer-part-2

This project is a classic 2D platformer built in Godot where your main goal is to guide your character through three distinct stages, collect coins and power-ups, defeat enemies by bouncing on their heads, and take down a final mini-boss.
• Level 1 (The Basics): An introductory stage featuring jumpable hills, patrolling slime enemies, moving spike traps, and trails of coins leading to the finish flags.
• Level 2 (Vertical Challenge): A more demanding vertical climb across floating platforms suspended over instant-kill spikes, complete with a speed and jump boost to help you make the leaps.
• Level 3 (Boss Arena): An enclosed chamber where the doors lock behind you until you defeat a giant, jumping slime boss.

Controls & Gameplay Mechanics

The controls are simple and responsive, built around classic platforming rules:
• Movement & Jumping: Move left and right using A / D or the Left / Right Arrow keys, and press Spacebar to jump.
• Combat: Bounce on top of enemies to deal damage and launch yourself upward. Basic purple slimes and flying bees take 1 hit, tougher red slimes take 2 hits, and the Level 3 boss requires 3 hits to defeat.
• Interactive Blocks: Jump into blocks from underneath to smash them with your head. Hitting yellow exclamation blocks drops a Gold Gem power-up.
• Health & Power-Ups: You start each run with 3 hearts. Grabbing a Gold Gem restores you to full health, turns your character yellow, and boosts both your movement speed and jump height until you take damage.
• Hazards: Touching enemies or moving spikes costs 1 heart and grants a brief moment of invulnerability, while falling onto ground spikes triggers an instant Game Over.

Project Setup & Getting Started

To get the project off the ground, I downloaded and extracted two free CC0 asset packs from Kenney—the New Platformer Pack and the UI Pack—and spun up a fresh 2D Godot project using the default viewport dimensions.

Folder Structure

To keep things tidy as the game grows, I organized the res:// directory into four color-coded folders:
• art (Red): Holds all extracted sprite sheets, tiles, and UI graphics.
• components (Yellow): Stores reusable game objects like coins, enemies, and interactive blocks.
• scenes (Purple): Contains the main game scenes and individual level layouts.
• scripts (Green): Keeps all GDScript files separated and easy to find.

Initial Scene & Background Design

With the folders ready, I created a base Node2D scene named main inside the scenes folder. To give the world a sense of depth right away, I set up a multi-layered parallax skyline background where stacked background elements scroll at different speeds as the camera moves.
