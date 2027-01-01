# The Tales of Link: Fourfold Fate

A survivor roguelite prototype and **GYM sandbox** set after the events of *The Legend of Zelda: The Minish Cap*. 

Rather than a complete, finished game, this project is focused on building **GYM scenes**—isolated test environments used to prototype, verify, and tune individual mechanics (like movement, automatic attacks, XP/leveling, and power-up behavior) to make sure they work as intended.

> **Project Scope:** Active prototype / mechanics testbed (not a full game).

## What's Included

- **GYM & Test Scenes:** Accessible directly from the main menu to isolate and verify gameplay mechanics.
- **Survivors-Style Core Loop:** Move around the arena while weapons and attacks trigger automatically.
- **Level-Up & Power-Up System:** Collect XP to test stat scaling (`HP`, `DEF`, `SPD`) and upgrades like **Smith's Sword**, **Centrifugal Flux**, and **Edge Tempering**.
- **Multiple Characters & Environments:** Playable test sprites (Link, Zelda, Ezlo) across *Minish Cap*-inspired maps.
- **Basic Menu Flow:** Title screen with Play, Credits, Options, GYM, and Exit.

## Controls

| Action | Input |
| :--- | :--- |
| Move | Movement keys (WASD / Arrow keys — update to match your build) |
| Attacks | Automatic |
| Back / Pause | `Esc` |

## Known Bugs & Missing Systems

- **Out-of-bounds spawns:** Enemies can currently spawn outside the playable border.
- **No defeat flow yet:** Character death handling and the lose banner have not been implemented.
- **Placeholder UI:** Some elements (such as `"New Text"` on the level-up panel) are still rough while mechanics are prioritized.

## Getting Started

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd <repo-folder>
