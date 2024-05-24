# Image to Video
```
ffmpeg -framerate 20 -i 20240502125110_%04d.jpg -c:v libx264 -profile:v high -crf 20 -pix_fmt yuv420p ~/Downloads/output.mp4
```