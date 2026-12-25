# Dungeons of Gorothod

**Version 0.6.2 — Public Release**

Descend into the Gorothod Mountains of Telos-Torey in a real-time, first-person fantasy dungeon crawler inspired by the pioneering 1982 game *Dungeons of Daggorath*. Green-phosphor wireframe graphics, a pulsing heartbeat, command-driven combat and original chiptune music evoke the early home-computer era.

## Play

Open `index.html` in a current desktop browser (Edge, Chrome or Firefox). No installation, server, external assets or account is required. Select Easy, Medium or Hard before entering the dungeon. Click the music button to enable the title theme if your browser blocks autoplay.

To host with GitHub Pages, place `index.html` in the root of the repository's main branch. In Settings → Pages, select Deploy from a branch, then `main` and `/ (root)`.

## Features

- Five original 33 × 33 dungeon layouts, each with a distinct phosphor palette.
- Fifteen creature types, including Minotaurs, Galdrogs, the Simulacrum Lich and Gorothod the Demilich.
- Real-time combat, hidden character progression and heartbeat-based fatigue.
- Randomized monster-carried loot, maps, level keys and locked doors.
- Individual item identification, magical ring incantations, restorative flasks and lockpicking.
- Pine, Lunar and Solar torches with progressive stippled darkness, magical visibility and lightable wall sconces.
- Local browser saves, fullscreen mode and three difficulty settings.

## Commands

Enter commands individually, pressing Enter after each one. To get started:

```
P L T
U L
P R SW
M
```

| Command | Action |
|---|---|
| M / M B | Move forward / backward |
| T L / T R | Turn left / right |
| A R / A L | Attack with right / left hand |
| E / L | Examine inventory and floor / return to dungeon view |
| G L [ITEM] | Pick up an item in the left hand |
| P R [ITEM] | Pull an item from the backpack into the right hand |
| R L [ITEM] | Reveal a held item's properties |
| U L / U R | Use a held item |
| S L / D L | Stow / drop a held item |
| OPEN / CLOSE | Operate the facing door |
| UNLOCK / PICK LOCK | Unlock with a key / attempt lockpicking |
| LIGHT TORCH / SNUFF | Ignite / extinguish a nearby wall torch |
| MAP | Read the current level's map if possessed |
| C D / C U | Descend / ascend |
| REST | Recover from exertion |
| ZSAVE / ZLOAD | Save / load in this browser |
| HELP | Show command help |
| PAUSE | Pause / resume |
| RESTART | Start a new adventure |

Arrow keys and Space are optional movement and attack shortcuts. Monsters remain active while you type commands, rest, or examine your inventory.

## Dungeon levels

1. The Forgotten Gate
2. The Serpent Catacombs
3. The Horned Labyrinth
4. The Ossuary of Echoes
5. The Tomb of Gorothod

## Release notes

Version 0.6.2 removes the development-only Playtest interface and its invulnerability, level selection, unlimited illumination, free map access, automatic door bypass and monster freezing. Normal gameplay and the three difficulty options are retained. Saves from earlier versions are not automatically imported. The game is client-side and does not attempt to prevent browser developer-tool modifications.

This is an independently developed browser game inspired by *Dungeons of Daggorath*, not an official port or an affiliated product. It uses custom code, artwork and audio. A software license has not yet been selected; public repository visibility alone does not grant an open-source license.
