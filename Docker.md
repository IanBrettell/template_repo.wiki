## Build

```bash
docker build -t <tag> <directory/with/Dockerfile>
```

## Run on local Mac

```bash
docker run -dit -p 8090:8090 -v ~/Documents/Repositories/Mafs/:/mount julia:1.6.0
```

Where:
- `-d`: detached
- `-it`: interactive
- `-v`: mount directory

## Clear cache

```bash
# Wide
docker system prune --all
# Remove exited images
docker rm $(docker ps -q -f status=exited)
# Clean dangling images
docker rmi $(docker images -f "dangling=true" -q)
```

## Convert Dockerfile to Singularity recipe

```bash
spython recipe code/snakemake/20210625/workflow/envs/r_4.1.0/Dockerfile code/snakemake/20210625/workflow/envs/r_4.1.0/r_4.1.0.def
```