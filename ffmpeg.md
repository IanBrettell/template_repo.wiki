## Make low-size video

```bash
ffmpeg -i <in_path.avi> \
  -c:v libx264 \
  -preset slow  \
  -profile:v high \
  -level:v 4.0 \
  -pix_fmt yuv420p \
  -crf 22 \
  <out_path.mp4>
```