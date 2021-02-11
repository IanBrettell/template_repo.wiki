## Build

```bash
docker build -t <tag> <directory/with/Dockerfile>
```

## Clear cache

```bash
# Wide
docker system prune --all
# Remove exited images
docker rm $(docker ps -q -f status=exited)
# Clean dangling images
docker rmi $(docker images -f "dangling=true" -q)
```