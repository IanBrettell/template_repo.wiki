## Singularity definition

```singularity
BootStrap: docker
From: rocker/tidyverse:latest

%post
    # Update
    apt update

    # Install linux libraries
    apt-get -y install libzstd-dev libwebp-dev libtiff5-dev libmagick++-dev

    # Install R packages
    R --slave -e 'install.packages(c("ijtiff", "magick", "BiocManager"), repos="https://cloud.r-project.org/")'

    # Install Bioconductor packages
    R --slave -e 'BiocManager::install("EBImage")'
```

## Build container

```bash
singularity build \
    --remote ../sing_conts/baseR.sif \
    envs/20210306_baseR.def
```

## Run container in shell on EBI cluster

```bash
module load singularity

bsub -XF -Is "singularity shell ../sing_conts/baseR.sif"
```

## Tiffs

```r
# Read specific frames
tif = ijtiff::read_tif(snakemake@input[[1]],
                       frames = snakemake@params[["start"]]:snakemake@params[["end"]])

# Write file
ijtiff::write_tif(tif, snakemake@output[[1]])
```

## Misc. image manipulation

```r
# read first frame of tiff
frame_1 = ijtiff::read_tif(in_file, frames = 1)

# display
display(frame_1)

# write to file (magick can't read directly...)
ijtiff::write_tif(frame_1, "tmp.tif")

# convert to magick image
frame_1_m = magick::image_read("tmp.tif")

# display
magick::image_display(frame_1_m)

# very big. show smaller
magick::image_display(magick::image_scale(frame_1_m, 800))

# add horizontal lines
line_coords = c(135, 276, 429, 567, 712, 860)

img = magick::image_draw(frame_1_m)
abline(h = line_coords, col = "white")

lined_img = image_scale(img, 1000)
dev.off()

image_write(lined_img, path = out_file, format = "png")
```