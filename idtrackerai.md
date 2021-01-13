# Install GUI-only version on Linux
```bash
conda create -n idtrackerai python=3.6
conda activate idtrackerai
pip install idtrackerai[gui]
# Throws up the following error if the next line isn't run
# qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
install libxcb-xinerama0
idtrackerai
```
