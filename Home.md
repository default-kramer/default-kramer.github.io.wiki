Welcome to the default-kramer.github.io wiki!


***
`//I am not a native english speaker so there might be typos in this`

`LATEST EDIT: 9/9/2025`
***
## How save data works

The save data is stored in different files:
* CMNDAT.BIN : Holds general info. Items (inventory and general item data), player stats and equipment,current island, NPC data, blueprints, recipes, crop states, party, island minimaps, and more.
* SCSHDAT.BIN : Saves the pictures in the in-game gallery.
* STGDATXX.BIN : Saves island info. Each island has its own ID (List below). It holds information like gratitude points, weather, time, blocks, chunk number, and more. ([Here's a list on all the mem allocation of the stgdat.](https://github.com/Sapphire645/DQB2IslandEditor/wiki/Info-on-all-memory-allocations-on-the-STGDATs))
* AUTOCMNDAT.BIN, AUTOSTGDAT.BIN : Autosave. Functions the exact same way as normal saves do.

Here's the list of IDs for the STGDAT files:
- [Source](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-10450205)
`add image?`

## How the game files work

The game has 3 main components. The BGM folder with the sound files, the LINKDATA.IDX, and LINKDATA.BIN.

The LINKDATA format is a standard in Koei Tecmo games. The IDX file holds the indices of all files that are inside of the LINKDATA file. This means that the only way to modify the game is to modify the LINKDATA, and makes modding very conversome. Replacing anything means editing the whole file.

Textures are saved as G1T files.<br>
Models are saved as G1M files.<br>
Animations are saved as G2A files.<br>
Text is formatted in binary with first the local pointers to the beggining of each dialogue, then the Unicode for the text.<br>
Dialogue is controlled by a file named "Text flow" by the debug build. This file is unidentified as of right now. It controls animations and the amount of dialogue in the interaction.<br>

# Main programs:

### 1. Save editors<br>
### 2. Process editors<br>
### 3. File editors<br>

# Save editors
## 1. [Turtle-Insect](https://github.com/turtle-insect)'s Save Data Editor
Has only been tested with Switch and Steam saves, but should work with all versions.<br>
There are 3 programs. Each one edits a different type of file from the save.

### Main Program: https://github.com/turtle-insect/DQB2

**English Translations:**
* ([TaoistYang](https://gbatemp.net/members/taoistyang.561959/)) [First Draft](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-9501716),  [Update](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-9504144)
* ([WillaGreyLala](https://gbatemp.net/members/willagreylala.563646/)) [Update 2](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-9816732)

**Story NPC ID List, Job ID List, and Customization ID List (by [Lilisaur](https://gamefaqs.gamespot.com/community/lilisaur))**
* [Spreadsheet](https://docs.google.com/spreadsheets/d/1TZ4MQrgOCqTjIC1AJ78ZId1YhttK1_N8/edit?gid=491133348#gid=491133348)

**NPC Customization ID Reference (by [언제나브레스](https://bbs.ruliweb.com/game/board/182513?search_type=member_srl&search_key=5391370)):**
* [Hair list](https://bbs.ruliweb.com/game/board/182513/read/9421273?search_type=member_srl&search_key=5391370)
* [Face list](https://bbs.ruliweb.com/game/board/182513/read/9421275?search_type=member_srl&search_key=5391370)
* [Body list](https://bbs.ruliweb.com/game/board/182513/read/9421285?search_type=member_srl&search_key=5391370)

**NPC Color ID Reference (by [Sapphire645](https://github.com/Sapphire645))**
* [Spreadsheet (incomplete as of right now)](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-10456898)

**Special items list**
* https://drive.google.com/file/d/1diJ3sDOwkZy73-UEFoE7jGkrEgWjYzcr/view

## 2. [Default-Kramer](https://github.com/turtle-insect)'s Hermit's Heresy tools
Allows you to edit the STGDAT files using drawing programs for big scale island modification.

### Main Program: https://github.com/default-kramer/HermitsHeresy

**Guide:** https://dqb-forever.com/hermits-heresy/

## 3. [Mugafo](https://github.com/Mugafo)'s Chunk Editor
Allows you to edit the STGDAT chunk data block by block. Inspired by the flattener in Turtle-Insect's save editor.

### Main Program: https://github.com/Mugafo/DQB2ChunkEditor

## 3.1. Chunk Editor Plus [Fork]
Updated version of the chunk editor with more features.

### Main Program: https://github.com/Sapphire645/DQB2ChunkEditorPlus

**Some additional links alongside this**
* [Images of all blocks and their IDs](https://www.tumblr.com/sapphire-rb/751291945137078272/all-of-dqb2s-blocks-with-their-ids)

## 4. Minimap Exporter
Not a save editor per say, but it is a save extracting tool. Gets all of the minimaps extracted in high quality.

### Main Program: https://github.com/Sapphire645/DQB2MinimapExporter

## 5. DQB2 Island Editor
This is a rework of the Chunk Editor + fork. It will include the functionalities of the Chunk Editor, plus the functionality of the minimap exporter and a minimap editor. It is unreleased as of right now.

### Main Program: https://github.com/Sapphire645/DQB2IslandEditor

## 6. [Playinful](https://github.com/playinful)'s Eye of Rubiss
This program is an island editor tool that renders the island in full 3d. Still in current development and unreleased as of right now.

### Main Program: https://github.com/playinful/DQB2_WorldEdit

## 7. DQB2 NPC Viewer
This program is a specialized NPC editor, that uses the in-game models to display the look of NPCs when editing.

### Main Program: https://github.com/Sapphire645/DQB2NPCViewer

# Process editors

## 8. [Turtle-Insect](https://github.com/turtle-insect)'s Process Editor
Live editing of the game. Only works in PC.
`I haven't used this one, so I can't add substantial commentary`

### Main Program: https://github.com/turtle-insect/DQB2ProcessEditor

**English Translations:**
* ([WillaGreyLala](https://gbatemp.net/members/willagreylala.563646/)) [Update 2](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-9816732)

## 9. [Cheat engine table thread](https://fearlessrevolution.com/viewtopic.php?t=11043)
`Adding for completion sake but I haven't used it either and I believe it's been made obsolete by the process editor`

# File editors
## 10. [Turtle-Insect](https://github.com/turtle-insect)'s LINKDATA Browser

Allows editing of the linkdata by extracting and reinjecting the files.

### Main Program: [Github Page](https://github.com/turtle-insect/DQB2), [Build](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947/post-9866411)

# Editing the files of DQB2:

Here is a compendium of all info related to editing this game's files. Most of his info was originally recompiled by [BenXC](https://gbatemp.net/threads/dragon-quest-builders-2-modding.572482/#post-9386327).

## Extracting Files:

### 1. [QuickBMS](https://github.com/LittleBigBug/QuickBMS) (Use the "Arslan" script)
### 2. [Steven's gas machine](https://www.xnalara.org/viewtopic.php?t=1001) (Use the "Arslan, The Wariors of Legend" option)
### 3. [Turtle-Insect](https://github.com/turtle-insect)'s LINKDATA Browser

## File Structure:

### [Documented by BenXC. Numbers vary between versions.](https://mega.nz/file/7yRRBIAa#vvKoh4G6SMQQyoc10_ZhfVKt99lhpGdWlmQyzwb5QPA)
`I have an extended notepad with more files identified`

## Reading/Editing files:

### ·G1T: [This video has everything you need to know (By BenXC)](https://www.youtube.com/watch?v=htxLAINoKZE)
As of right now its possible to fully edit the textures in-game. For editing textures inside weapon/character models see below.

### ·G1M: [This Github page has most information available on model editing.](https://github.com/Sapphire645/DQB2ModelUnpacker)<br>
[And here is a more in depth guide](https://gbatemp.net/threads/dragon-quest-builders-2-modding.572482/#post-9386327)
As of right now this proyect does not support item editing (as the python script can't extract the file)

### ·G2A: The ftm_g1m pluggin for noesis allows you to preview animations. Enter it, go to 'bLoadG1AG2AFolder' and set it to true.

### ·Text Files: 
*There is an old obsolete tool for translation: https://gbatemp.net/threads/dragon-quest-builders-2.528161/*
For text editing the best tool that exists is the [script dump](https://drive.google.com/file/d/1b3XCs_ssjch-EkvYdMCCxm9IuEuiZJrs/view). You can use that to cross reference and find the text you want. Numbers vary between versions.<br>
UPDATE: [There is a program now](https://github.com/Sapphire645/DQB2TextEditor). It's unreleased as of now but if you build it it should work fine.


## Misc. data:
- Look at this [thread](https://gbatemp.net/threads/dragon-quest-builders-2-save-editor-pc-steam.558947), it has a lot of info.


`I completely ran out of steam. I'll try to add more later.`
