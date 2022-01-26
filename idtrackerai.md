# Install GUI-only version on Linux

## On Parallels Desktop 16 running on MacOS

```bash
# Install Miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
chmod +x Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
# Install idtrackerai
conda create -n idtrackerai python=3.6
conda activate idtrackerai
pip install idtrackerai[gui]
# Throws up the following error if the next line isn't run
# qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
sudo apt install libxcb-xinerama0
# Run idtrackerai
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

# Saul's Dockerfile:

## GUI

```
FROM continuumio/miniconda3:4.10.3p1
ENV DEBIAN_FRONTEND=noninteractive
RUN conda install python=3.6 &&\
    /opt/conda/bin/pip3 install “idtrackerai[gui]”
RUN apt update -y &&\
    apt install -y locales &&\
    echo “LC_ALL=en_US.UTF-8" >> /etc/environment &&\
    echo “en_US.UTF-8 UTF-8” >> /etc/locale.gen &&\
    echo “LANG=en_US.UTF-8" > /etc/locale.conf &&\
    locale-gen en_US.UTF-8 &&\
    apt install -y qtbase5-dev
# If run with singularity the guest user is the same as the host user
# If run from docker the user is root
# this is required for idtrackerai_test run on singularity since idtrackerai_test writes to its own directory
RUN chmod -R 777 /opt/conda/lib/python3.6/site-packages/idtrackerai*
ENTRYPOINT idtrackerai
LABEL note=“\
This is not an official container for idtrackerai. \
This countainer can only be run with singularity (required for the GUI). \
It was built from continuumio/miniconda3:4.10.3p1 and the pip package idtrackerai. \
Refer to the respective maintainers for problems with those. \
Absolutely no warranty implied, use at your own risk.\
”
LABEL how.to.test=“\
Open a shell in the container using singularity \‘run --writable-tmpfs\’ and run \
\‘idtrackerai_test -o [output_dir]\‘. Note that the output directory must be specified \
otherwise idtrackerai_test tries to write on its own directory in /opt and fails since \
there is not enough space. The \‘--writable-tmpfs\’ flag is also required since \
idtrackerai_test also edits some small files in its own directory in /opt even when the \
output directory is set.\
”
LABEL maintainer=“saul@ebi.ac.uk”
```

## GPU

```
FROM saulpierottiebi/idtrackerai_cpu_gui:latest
RUN conda install tensorflow-gpu=1.13
LABEL note=“\
    Refer to the container image saulpierottiebi/idtrackerai_cpu_gui for all the notes and testing \
    procedures.\
”
LABEL maintainer=“saul@ebi.ac.uk”
```