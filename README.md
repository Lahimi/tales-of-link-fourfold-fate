# The Tales of Link: Fourfold Fate

A survivor roguelite prototype and **GYM sandbox** set after the events of *The Legend of Zelda: The Minish Cap*.

Rather than a complete, finished game, this project is focused on building **GYM scenes**—isolated test environments used to prototype, verify, and tune individual mechanics (such as movement, automatic attacks, XP/leveling, and power-up behavior) to make sure they work as intended.

> **Project Scope:** Active prototype / mechanics testbed (not a full game).

## What's Included

- **GYM & Test Scenes:** Accessible directly from the main menu to isolate and verify gameplay mechanics.
- **Survivors-Style Core Loop:** Move around the arena while weapons and attacks trigger automatically.
- **Level-Up & Power-Up System:** Collect XP to test stat scaling (`HP`, `DEF`, `SPD`) and upgrades like **Smith's Sword**, **Centrifugal Flux**, and **Edge Tempering**.
- **Multiple Characters & Environments:** Playable test sprites (Link, Zelda, Ezlo) across *Minish Cap*-inspired maps.
- **Basic Menu Flow:** Title screen with `Play`, `Credits`, `Options`, `GYM`, and `Exit`.

## Controls

| Action | Input |
| :--- | :--- |
| Move | Movement keys (WASD / Arrow keys — update to match your build) |
| Attacks | Automatic |
| Back / Pause | `Esc` |

## Known Bugs & Missing Systems

- **Out-of-bounds spawns:** Enemies can currently spawn outside the playable border.
- **No defeat flow yet:** Character death handling and the lose banner have not been implemented.
- **Placeholder UI:** Some elements (such as `"New Text"` on the level-up panel and HUD contrast over dark foliage) are still rough while mechanics are prioritized.

## Getting Started

1. Go to the **Releases** section of this repository.
2. Under **Assets**, download **`The.Tales.of.Link.Fourfold.Fate.zip`** (~36.1 MB).
3. Extract the `.zip` archive to a folder on your computer.
4. Run the executable inside the extracted folder.
5. From the title screen, select **GYM** to test individual mechanics (or **Play** to try the main loop).

## Disclaimer

*The Tales of Link: Fourfold Fate* is a non-commercial, fan-made prototype and mechanics-testing sandbox created for educational and development purposes. It is not affiliated with, endorsed by, sponsored by, or associated with Nintendo. *The Legend of Zelda*, *The Minish Cap*, and related characters, names, and assets are trademarks/property of their respective owners.
