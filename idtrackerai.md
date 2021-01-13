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

# Change default settings
Save in file named `local_settings.py` in same folder as where you run `idtrackerai`:
```bash
NUMBER_OF_ANIMALS_DEFAULT = 2
MIN_THRESHOLD_DEFAULT, MAX_THRESHOLD_DEFAULT = 0, 170
MIN_AREA_DEFAULT, MAX_AREA_DEFAULT = 80, 300
```
