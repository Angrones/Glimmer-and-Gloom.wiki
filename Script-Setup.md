Now that you've installed the requirements, it's time to look at the Script's settings. The script includes some settings you can edit.

# Solver.py
- **GLIMMER_FILE_LOC** & **GLOOM_FILE_LOC** are the PNGs that the Script will use to detect the tiles. Glimmer for the Light tiles and Gloom for the Shadow tiles.
  - Simply add "[name].png"! The script will detect the files are inside the same folder as it.
- **TILE_REMOVE_LENIENCY** and **TILE_SORT_LENIENCY** define the tiles (already defined by the PNGs) in the board through pixel difference. The former focuses on the tile removal, while the latter focuses on the row location.
- **CLICK_DELAY** is the default click delay, it's at its lowest.
- **BAN_EVASION_MODE** is self-explanatory. Default set to True.
  - **DELAY_FUZZING** adds additional delay to the click, so if you feel the click is going too fast or too slow, change the speed here.
  - **HOVER_FUZZING** alters the mouse position within the tile (PNGs) limits.
- **CONFIDENCE_VALUE** alter the script's detection level of the tiles' PNGs. For more information, check [Confidence & PNGs]().

# Autorun.py
- **PLAY_FILE_LOC** similar to GLIMMER_FILE_LOC and GLOOM_FILE_LOC, it's the 'Play Now' PNG.
- **GAME_DELAY_1** adds a delay between starting a new game and letting the board load.
- **GAME_DELAY_2** adds a delay between finishing the board and loading the result screen.
- **CONFIDENCE_VALUE** has the same functionality as Solver.py's CONFIDENCE_VALUE but for the Play button. For more information, check [Confidence & PNGs]()
- **NUM_LOOPS** how many round will the Autorun.py loop for. Default setting will obtain all 75,000 Treasure in one sitting (`18*4000 = 72,000+3000 (19th round) = 75,000`).

> [!WARNING]
> DO NOT MESS WITH "n = 1"! This is what helps the Autorun.py script to determine how many loops should it go for.

## Fail-safes
Sometimes, something may happen and you need to abort the script. Not to worry as the script has two fail-safes - the Mouse Box and the End Script Key.
- Mouse Box stands for a "safe area" the mouse can be dragged to end the script. You can use **MOUSE_EXIT_BOX** to alter the box's size.
- End Script Key stands for a key you can press to end the script. Use **END_SCRIPT_KEY** to assign to the desired key. 
  - Make sure to hold the key a bit, and not spam it!

## Renaming Scripts
To rename the scripts, you can change the file's name directly. However, remember to edit the [Autorun.py's Line 6](https://github.com/Angrones/Glimmer-and-Gloom/blob/24144cf847fcf36d256b29d7da9dbbd288e299d9/autorun.py#L6), "`from solver import *`" to `from [NAME] import *` with the new name *without* the file extension. Otherwise, Autorun.py will not be able to find the Solver.py file.

---
# Run the Script
To run the script, type "cmd" on the folder's address bar, then open Glimmer and Gloom. Drag the wind to the far left edge of the screen to trigger the native vertical double-window display. This should allow you to have both the game and script on view. In the Command Prompt, type "autorun.py" to run the assigned number of round, and enjoy.
<p align="center"><img height="300" src="https://user-images.githubusercontent.com/102916830/198889212-77617e8a-ae71-4444-9951-4d7d7b77b337.png"></p>