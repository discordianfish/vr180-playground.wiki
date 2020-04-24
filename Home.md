# Notes
Send video:
```
ffmpeg -f v4l2 -input_format mjpeg -i /dev/video2 -c:v copy -f mpegts udp://192.168.1.1:8881
```

Receive video:
```
socat -u udp-recv:8881 FILE:right.ts,create
```