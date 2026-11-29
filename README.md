# 🐉 Dragonfire

Fly a dragon over a medieval town and set it on fire. Arrows bounce off you (well, they stick in you), the townsfolk throw buckets of water, and the sheep are wearing dynamite.

**Play it:** https://stuartaccent.github.io/dragonfire/

It's a single `index.html` built with [Three.js](https://threejs.org) 0.160 from a CDN. There's no build step and nothing to install.

## What's in it

- **A town to burn.** About 700 houses, four churches, a castle and a forest. Fire spreads downwind, rain puts it out, and burned buildings slump into smoking ruins.
- **Townsfolk.** They scream in speech bubbles and run from you. The brave ones throw water to save burning houses, and they take your points back if they manage it. Ruins get rebuilt when you're not looking ("I JUST rebuilt that!").
- **Castle defenders.** Archers and a ballista shoot at you. The arrows are harmless, but they stick in you until you roar them off.
- **Sheep.** Swoop low to snatch one. It dangles from your claws bleating, then drops and explodes on landing. Burn them and they run around squeaking.
- **Dynamite.** A few houses secretly store dynamite. They flatten everything nearby and set off chain reactions.
- **Lakes.** Breathe fire on the water and it boils off in clouds of steam.
- **Missions, score and combos.** Your best score and your record for most things burned at once are saved in your browser.
- **Night, rain and timed showers.** Windows light up after dark.

## Controls

| Key | Action |
|---|---|
| ← → / A D | Turn |
| ↑ ↓ / W S | Dive / climb (flying) · forward / back (walking) |
| Shift | Boost (flying) · run (walking) |
| Space | Breathe fire ahead (hold for a bigger blast) |
| Left mouse | Breathe fire where you point |
| Right mouse drag | Look around |
| L | Land / take off |
| R · G | Roar · growl |
| N · K | Night · rain |
| P · Esc | Pause |
| M · T · H | Mute · settings · controls |

Gamepads work too. Press H in-game for the full mapping.

## Settings

Press **T** to open the settings panel. Sliders cover:

- **World:** wind and rain showers
- **Fire:** fire heat and reach, burn time and spread
- **Dynamite:** how many houses store dynamite, and the blast radius
- **Townsfolk:** firefighters and how fast ruins are rebuilt
- **Sound:** volume

Your settings are saved in your browser.

## Running locally

The game loads sounds and ES modules, so it needs a web server rather than opening the file directly:

```sh
python3 -m http.server
```

Then open http://localhost:8000. It needs an internet connection to fetch Three.js.

## Credits

The sound effects are from [Pixabay](https://pixabay.com) under the Pixabay Content License; see [`sounds/CREDITS.txt`](sounds/CREDITS.txt). Everything else is synthesized with Web Audio or drawn in code.
