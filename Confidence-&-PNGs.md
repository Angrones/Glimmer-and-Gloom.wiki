**CONFIDENCE_VALUE** or just Confidence is how well can the script detect the Glimmer.png and Gloom.png (**PNGs**) that correspond to the board tiles, they systematically work together.
<p align="center">The higher the Confidence, the better the script can detect the PNGs as the tiles.</p>
<p align="center">↕</p>
<p align="center">The more evenly matched the PNGs are to the board tiles, the better the script can confidently detect the PNGs on the board.</p>
It's important to evenly match these two elements, otherwise the Script won't be able to work. To get the PNGs, you must first set up your board according to how it suits you the best - change the zoom, align the windows around, etc. 
The important factors are:
1. Make sure the board is visible.
2. Make sure the script is visible.

## PNGs
The PNGs must represent _all_ the tiles of _your_ board and the Play button, meaning the PNG you choose must be taken directly from a screenshot of your current display setup of the board. This means, say... you zoomed your browser window to 80% to see the whole board, this means THAT's your display setup. The PNGs must evenly match the tiles on the board without any major visual differences as seen in the pic below, otherwise it will display the "_list index out of range_" error.
<p align="center"><img height="150" src="https://user-images.githubusercontent.com/102916830/198897941-416dac1f-4fd9-4417-adf9-0d2252b03802.png"></p>

## Confidence
After gathering the new PNGs, you must set up the solver.py's Confidence according to how the Script can confidently (no pun intended) think they can detect the PNGs as tiles. I recommend doing a run with the script (type solver.py in the cmd from [Script Setup](# Confidence & PNGs
**CONFIDENCE_VALUE** or just Confidence is how well can the script detect the Glimmer.png and Gloom.png (**PNGs**) that correspond to the board tiles, they systematically work together.

Sometime, you don't have to edit the Autorun.py's Confidence at all.

---
In my case, I have a system scaling that isn't divisible by 100 hence my tiles being riddled with visual differences, the PNGs I have are very small with minor differences but because they aren't perfect, the Script would only work if I lowered the Confidence to .8 and made the PNGs ridiculously tiny.