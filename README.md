# Project Diablo 2 Hero Editor

A small, offline browser editor for Project Diablo 2 `.d2s` character saves. It runs as a static page; saves are read and edited in your browser and are not uploaded to a server.

## Use

1. Download `index.html` from this repository and open it in a current desktop browser.
2. Select a copy of your character's `.d2s` file.
3. Edit the character fields or inspect an item, then apply the edits.
4. Download the new file ending in `_edited.d2s` and place it in the PD2 save folder after closing the game.

The original file is not overwritten. Keep a separate backup before replacing any save in your game folder.

## Current editing support

- Character name, level, experience, attributes, available stat and skill points, current and maximum life, mana and stamina, and gold.
- Safe fixed-width item fields, including identification, ethereal state, item level, position, durability, quantity and socket count where those fields exist.
- D2S size and checksum repair on export.

Variable-length item properties, unique/set identity fields, adding or removing items, per-skill allocation, and shared stash files are not editable in this build. The item property panel can inspect some known PD2 markers, but that diagnostic is heuristic and does not validate every modded property.

## Safety and compatibility

This is an independent community tool and is not affiliated with Blizzard Entertainment or Project Diablo 2. It has not been validated against every PD2 season or modded save format. Always test on copies and verify that the game loads the exported save before relying on it.
