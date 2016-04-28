## 1 <a name="Overview"></a>概述

PLDroidPlayer 是一个适用于 Android 平台的音视频播放器 SDK，可高度定制化和二次开发，为 Android 开发者提供了简单、快捷的接口，帮助开发者在 Android 平台上快速开发播放器应用。

### 1.1 <a name="Features"></a>特性

- [x] 基于 [ijkplayer](https://github.com/Bilibili/ijkplayer) ( based on [ffplay](http://ffmpeg.org/) )		
- [x] Android Min API 9		
- [x] 支持 RTMP 和 HLS 协议的直播流媒体播放
- [x] 支持常见的音视频文件播放（MP4、M4A、flv 等）
- [x] 支持 MediaCodec 硬件解码
- [x] 提供播放器核心类 `PLMediaPlayer`
- [x] 提供 `PLVideoView` 控件
- [x] 提供 `PLVideoTextureView` 控件
- [x] 支持多种画面预览模式
- [x] 支持画面旋转（0度，90度，180度，270度）
- [x] 支持纯音频播放，并支持后台运行
- [x] 可高度定制化的 `MediaController`		
- [x] 支持 ARM, ARMv7a, ARM64v8a, X86 主流芯片体系架构

## 2 <a name="Audience"></a>阅读对象
 
 本文档为技术文档，需要阅读者：

  - 具有基本的 Android 开发能力
  
## 3 <a name="SDK-min-requirement"></a>SDK 最低要求

Android 2.3 (API 9) 及其以上