<p align="center">
  <img src="docs/icon-128.png" alt="Mausritter for Foundry VTT icon" width="128">
</p>

<h1 align="center">Mausritter for Foundry VTT</h1>

<p align="center">Run Mausritter games in Foundry VTT with print-style sheets, draggable item cards, and compendiums.</p>

<p align="center">
  <a href="https://github.com/apoapostolov/Mausritter-for-Foundry-VTT"><img src="https://img.shields.io/badge/type-Foundry%20VTT%20system-blue" alt="Foundry VTT system"></a>
  <a href="https://github.com/apoapostolov/Mausritter-for-Foundry-VTT"><img src="https://img.shields.io/badge/Foundry-v14-blue" alt="Foundry VTT v14"></a>
  <a href="https://github.com/apoapostolov/Mausritter-for-Foundry-VTT/releases/latest"><img src="https://img.shields.io/github/v/release/apoapostolov/Mausritter-for-Foundry-VTT" alt="Latest stable release"></a>
  <a href="https://github.com/apoapostolov/Mausritter-for-Foundry-VTT/releases/tag/v14.0.0"><img src="https://img.shields.io/badge/last%20release-2026--09--09-blue" alt="Last release 2026-09-09"></a>
  <a href="https://github.com/apoapostolov/Mausritter-for-Foundry-VTT/blob/main/LICENSE.txt"><img src="https://img.shields.io/badge/code%20license-MIT-blue" alt="System code licensed MIT"></a>
</p>

## About this system

This is an unofficial Mausritter system for Foundry VTT v14 (minimum 14.0.0, verified 14.367). It is the Apo fork of Futilrevenge's unofficial system. Mausritter is the property of Isaac Williams and Losing Games, and can be purchased at [mausritter.com](https://mausritter.com/).

![Mausritter for Foundry VTT running in a game](docs/hero.png)

## Features

### Character sheets

Character, Creature, and NPC sheets are based on the standard print sheets. The gallery glyph on a character portrait opens a selection of built-in mouse portraits. Click the portrait to use your own image file.

### Item cards

The inventory uses item cards that can be moved freely on a sheet or between sheets, with CTRL+Drag to copy. Cards carry automated rolls and usage dots: left-click a dot to increase it and right-click to decrease it. Clicking a medium weapon's damage value swaps between one-handed and two-handed damage.

### Compendiums

Compendiums contain all items, weapons, conditions, and spells from the game.

### Storage

Storage actors have adjustable slot counts. Use one for a cart, chest, bank, or treasure hoard.

### Rolls

Stats roll through a built-in advantage and disadvantage system.

### Macros

Drag an item into the hotbar to make a macro, or run this command to make a macro for any item:

```
game.mausritter.rollItemMacro("itemName");
```

Create a new macro with this command for skills:

```
game.mausritter.rollStatMacro();
```

## Screenshots

Capture details are in [docs/screenshots.md](docs/screenshots.md).

This is a character sheet in a running game:

![Mausritter character sheet in Foundry VTT](docs/screenshots/character-sheet.png)

Item cards on a sheet:

![Mausritter inventory and sheet in Foundry VTT](docs/screenshots/inventory.png)

## Credits and licensing

Mausritter is the property of Isaac Williams and Losing Games. The official game Weapon, Item, and Spell Icons by Isaac Williams are licensed CC-BY. The sample Rat portrait from the official book was allowed with permission from Isaac Williams. Other icons used in this system are from [Flaticon](https://www.flaticon.com). The system code is MIT licensed under the terms in [LICENSE.txt](https://github.com/apoapostolov/Mausritter-for-Foundry-VTT/blob/main/LICENSE.txt).
