# mediamtxTest
关于mediamtx生成hls或webrtc流，可直接在网页上播放

1.mediamtx 版本为1.15.1
2.第三方流为rtsp或rtsm,比如为rtsp://ip:port/r1 推送到mediamtx服务器
3.在网页浏览器google中，不需要安装任何插件，可以拉取这路流，并播放

## 解决方案

### 安装和运行
- MediaMTX 二进制文件已下载到 `bin/` 目录。
- 运行 `./run.sh` 启动 MediaMTX 服务器（默认端口 8888）。

### 推流
使用 RTSP 或 RTMP 将流推送到服务器，例如：
- RTSP: `ffmpeg -i input.mp4 -f rtsp rtsp://localhost:8554/r1`
- RTMP: `ffmpeg -i input.mp4 -f flv rtmp://localhost:1935/r1`

### 播放
- 打开 `index.html` 在浏览器中查看 HLS 流。
- HLS URL: `http://localhost:8888/r1/index.m3u8`
- WebRTC 可通过 MediaMTX 的 WebRTC 播放器实现（需要额外配置）。

### 注意
- 确保防火墙允许相关端口。
- 对于 WebRTC，需要使用 HTTPS 或 localhost。