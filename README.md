# Last Gondola

Car 07 switches on its lights above the snow. Which house answers first?

![A red gondola slips behind a fir, then the village lights up below it.](preview.gif)

[Watch in 1080p at 48 fps](demo.mp4) · [Download the offline player](https://github.com/Haihe2026/stream-stvsr-last-gondola/archive/refs/heads/main.zip) · [简体中文](README.zh-CN.md)

This eight-second silent short is an original Canvas animation. We drew a thin cable, a passing tree and dozens of tiny windows to give you three places to look when testing video super-resolution and frame interpolation. The movie and both stills come from the animation. No model was run.

### Find the missing frame

1. Unzip the download and open **index.html** in a recent browser. The player works offline without a build or account. Press **Play** once to see the story.
2. Pick **Pine crossing**. Go back one frame to 160, then forward to 161. Watch the branch slide across the passenger's yellow hat.
3. Switch to **Sample** and repeat. The player shrinks each even frame to 480 × 270 and holds it for two frames. The branch now stands still for that step. **Split** puts the sample on the left and the original on the right. **Save PNG** captures the current view at 1920 × 1080.

For the two lighting cues, start near frame 201 for the car and scrub through 246 for the houses. Look for the first lit windows beside the clock tower. Slower devices may skip frames during playback. Step through them manually or use the MP4 for timing.

### Make a 24 fps input

Run this in the extracted folder with FFmpeg and libx264 installed.

```sh
ffmpeg -i demo.mp4 -vf "select='not(mod(n,2))',setpts=N/(24*TB),scale=480:270:flags=lanczos" -r 24 -an -c:v libx264 -crf 16 -pix_fmt yuv420p gondola-input.mp4
```

This makes an eight-second, 192-frame input. Keep the 384-frame **demo.mp4** as your reference. The player samples the drawing directly. The command resizes compressed video with Lanczos, so the pixels can differ. For a restoration experiment, align your own result at 1920 × 1080 and 48 fps with the reference by time. Check the odd frames for a second cable, a doubled branch or a window that glows too soon. [Shot prompts and inspection notes](prompts.md)

### Make a still comparison

Save [Departure](before.png) and [Home lights](after.png). Open [Teruns Before & After Studio](https://teruns.com/before-after-studio?utm_source=github&utm_medium=last_gondola&utm_campaign=before-after-studio&utm_content=before-after-studio), choose both frames, select **Side by side** and fit the full images before exporting a PNG. These are two moments in one story. The linked web tool arranges stills. All animation and frame sampling happen in the offline player.

[Explore more motion examples](https://github.com/Haihe2026/awesome-ai-motion-examples)

### Research context and rights

[Stream-STVSR model card](https://huggingface.co/ATH-MaaS/Stream-STVSR) · [Official implementation and license](https://github.com/ATH-MaaS/Stream-STVSR#license-and-acknowledgments)

The release of Stream-STVSR, which combines streaming video upscaling and frame interpolation, inspired this independent exercise. Its public demo takes video input. The authors limit their code and weights to noncommercial academic research under CC BY-NC-SA 4.0. Third-party terms also apply. This repository includes none of those assets and calls no hosted inference service. The [MIT license](LICENSE) covers the original Teruns player, drawings, movie and accompanying materials.
