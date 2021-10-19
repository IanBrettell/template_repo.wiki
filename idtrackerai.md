# Install GUI-only version on Linux

## On Parallels Desktop 16 running on MacOS

1. Create Ubuntu desktop
2. Enter terminal and update system packages
```bash
sudo apt update
sudo apt upgrade
```
3. Download `Miniconda`
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
```
4. Check the integrity of the downloaded file
```bash
sha256sum Miniconda3-latest-Linux-aarch64.sh
```
5. Install `Miniconda`
```bash
bash Miniconda3-latest-Linux-aarch64.sh
```
6. Install `idtrackerai`

```bash
# New
conda create -c conda-forge -n idtrackerai python=3.6
conda activate idtrackerai†
```


```bash
# Old
conda create -n idtrackerai python=3.6
conda activate idtrackerai
pip install idtrackerai[gui]
# Throws up the following error if the next line isn't run
# qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
install libxcb-xinerama0
idtrackerai
```
# Install on Google Colab
```bash
# Mount drive
from google.colab import drive
drive.mount('/gdrive')
%cd /gdrive/MyDrive/pilot_paper/idtrackerai
# Install idtrackerai
pip install imgaug==0.2.7
pip install idtrackerai[gpu]
# Run in terminal mode
sample=20190611_1658_icab_ho5_R_q1_novel_object
input_video=$(echo videos/$sample'.mp4')

idtrackerai terminal_mode \
  --_video $input_video \
  --_bgsub 'True' \
  --_intensity [0,190] \
  --_area [80,300] \
  --_range [0,18395] \
  --_nblobs 2 \
  --_session $sample \
  --exec track_video
```

# Change default settings
Save in file named `local_settings.py` in same folder as where you run `idtrackerai`:
```bash
NUMBER_OF_ANIMALS_DEFAULT = 2
MIN_THRESHOLD_DEFAULT, MAX_THRESHOLD_DEFAULT = 0, 170
MIN_AREA_DEFAULT, MAX_AREA_DEFAULT = 80, 300
```

# Run on EBI cluster

```
homehps
cd pilot
bsub -M 10000 -XF -P gpu -gpu - -Is \
    """
    singularity shell \
        --nv \
        sing_conts/idtrackerai_cont.sif
    """
```
