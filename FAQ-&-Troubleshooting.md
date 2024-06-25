# Troubleshooting Q&A
**Q:** I'm having issues installing Python and/or the other additions.

**A:** We suggest searching on how to install Python. As for the other additions, Python requires to be installed in PATH which lets you use Python commands through the Command Prompt. To check if Python is installed in your PATH, consult this [article](https://projects.raspberrypi.org/en/projects/using-pip-on-windows/4).

---
**Q:** When I started the Script, I got a "_IndexError: list assignment index out of range/IndexError: list index out of range_" error.

**A:** This is because your PNGs are not taken from how your screen displays the G&G board. The PNGs **must** be direct screenshot of _your_ board display in order to represent the tiles, make sure to read [Confidence & PNGs](https://github.com/Angrones/Glimmer-and-Gloom/wiki/Confidence-&-PNGs) Section for more information.

---
**Q:** When I starter the Script, I got a "_TypeError: 'Nonetype' object is not subscriptable_" error.

**A:** Usually, this is the first error that will appear and it's due to the Solver.py's Confidence being too high to be able to detect the current PNGs as the tile. We recommend to first edit the PNGs (read [Confidence & PNGs](https://github.com/Angrones/Glimmer-and-Gloom/wiki/Confidence-&-PNGs) Section for more information), if it still displays the error, decrease the Confidence from .9 to .8 and so on depending on whether or not it keeps getting the error.
