# 末班缆车

红色的 07 号缆车亮起车灯。山谷里，哪扇窗最先回应？

![缆车掠过松枝，暮色中的雪村依次亮起灯火。](preview.gif)

[看 1080p、每秒 48 帧的原片](demo.mp4) · [下载离线播放器](https://github.com/Haihe2026/stream-stvsr-last-gondola/archive/refs/heads/main.zip) · [English](README.md)

这部 8 秒无声短片由 Teruns 用 Canvas 绘制。细缆、遮住车窗的松枝和陆续亮起的窗户，分别用来观察线条、遮挡和亮灯时机。影片和两张剧照都来自原创动画，未调用模型。

### 找到消失的一帧

1. 解压后用新版浏览器打开 **index.html**，点 **Play**。播放器可以断网使用，无须账号或安装依赖。
2. 点 **Pine crossing**，按 **−1** 回到第 160 帧，再按 **+1** 到第 161 帧，观察松枝如何掠过乘客的黄帽子。帧号从 0 开始。
3. 切到 **Sample** 再试。播放器只取偶数帧，缩至 480 × 270，每帧停留两格。这次松枝没有动。选 **Split** 可看左侧低清采样和右侧原画，**Save PNG** 将当前视图保存为 1920 × 1080 图片。

从第 201 帧附近看到第 246 帧，留意车灯和钟楼附近几扇窗的亮灯顺序。设备较慢时实时播放可能跳帧，可以手动逐帧查看，或用 MP4 核对时序。

### 制作每秒 24 帧的练习素材

安装带 libx264 的 FFmpeg，在解压目录执行以下命令。

```sh
ffmpeg -i demo.mp4 -vf "select='not(mod(n,2))',setpts=N/(24*TB),scale=480:270:flags=lanczos" -r 24 -an -c:v libx264 -crf 16 -pix_fmt yuv420p gondola-input.mp4
```

得到 8 秒、192 帧的输入片。保留 384 帧的 **demo.mp4** 作参考。播放器直接缩放原画，命令用 Lanczos 缩放压缩过的视频，像素会有差异。自行做复原实验时，把结果按时间对齐至 1920 × 1080、每秒 48 帧，先看奇数帧有没有双缆、重影或提前亮起的窗户。[创作提示词与观察方法](prompts.md)

### 自己做一张日暮对照图

保存[出发](before.png)和[归家](after.png)两帧，进入 [Teruns 双图工作室](https://teruns.com/before-after-studio?utm_source=github&utm_medium=last_gondola&utm_campaign=before-after-studio&utm_content=before-after-studio)，选入两图，点击 **Side by side**，调至完整显示后导出 PNG。这是同一段故事的两个时刻。在线工具负责双图排版，动画和逐帧采样由离线播放器完成。

[继续试做其他动态作品](https://github.com/Haihe2026/awesome-ai-motion-examples)

### 研究背景与授权

[Stream-STVSR 模型卡](https://huggingface.co/ATH-MaaS/Stream-STVSR) · [官方实现及许可](https://github.com/ATH-MaaS/Stream-STVSR#license-and-acknowledgments)

Stream-STVSR 将视频超分辨率与补帧结合，官方示例以视频为输入。本练习由此次发布启发。作者将其代码与权重限定于非商业学术研究，采用 CC BY-NC-SA 4.0，第三方材料另有条款。本项目未包含这些材料，也不调用云端推理服务。Teruns 自制的播放器、画面、影片与文档采用 [MIT 许可](LICENSE)。
