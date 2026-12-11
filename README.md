# Pop3D

**Free 2D to 3D for your VR headset. Any movie, show or video, in real 3D, live.**

<p align="center"><img src="docs/img/parallax.gif" width="560" alt="Photo of a lake split into depth layers, moving like 3D"></p>

Pop3D is a free Windows app that turns 2D movies, shows and videos into stereoscopic 3D **while they play**, and shows
them on a Meta Quest or any PC VR headset. There's no pre-conversion step and nothing is uploaded: your NVIDIA RTX
graphics card does it all, frame by frame.

<p align="center"><b><a href="https://github.com/Sindelitcis/pop3d/releases/latest">Download Pop3D for Windows</a></b>
· <a href="https://www.meta.com/experiences/1331076283427448/">Pop3D for Meta Quest</a>
· <a href="https://pop3d.quest">pop3d.quest</a></p>

<p align="center"><a href="README.pt-BR.md">Português</a></p>

**Requirements:** Windows 10/11 (64-bit) · NVIDIA GeForce RTX 20 series or newer · 15 GB free ·
Meta Quest 2, 3, 3S or any SteamVR/OpenXR headset

## What it does

- **Your movies in 3D:** 2D movies and shows become 3D as you watch. 3D movies (SBS, top-bottom) play as they are.
- **Your PC screen in 3D:** YouTube, streaming sites in the browser and games show up in 3D in the headset.
- **Wireless on Quest:** with the free Pop3D app for Meta Quest, the picture comes over Wi-Fi from your PC.
- **A place to watch:** a dark room, a cinema with lights off, dimmed or on (the movie's colors light up the walls),
  or passthrough to your real room.
- **Subtitles and audio tracks:** embedded SRT/ASS/WebVTT tracks or .srt/.ass/.vtt files next to the movie, and audio
  track switching, right from the headset.
- **Export to SBS:** convert a file to Full or Half side-by-side 3D (`_LRF_Full_SBS.mp4`) and watch it later in any
  VR player (4XVR, Skybox, DeoVR...).
- **Fully automatic:** it finds your graphics card, picks the best quality and finds your headset on its own. It also
  updates itself. In 15 languages.

## How it works

1. For every frame, an AI model estimates how far each point is from the camera.
2. With that depth, the image is split into layers, from nearest to farthest.
3. What was hidden behind foreground objects is filled in, so no holes appear when the view shifts.
4. Two slightly different images come out, one for each eye, and the headset shows them as 3D.

It all runs on your PC's graphics card while the movie plays. Depth comes from
[Video Depth Anything](https://github.com/DepthAnything/Video-Depth-Anything) through
[iw3](https://github.com/nagadomi/nunif) by nagadomi, on PyTorch with CUDA. On Meta Quest, the PC sends the picture over
Wi-Fi to the [Quest app](https://github.com/Sindelitcis/pop3d-quest), which is open source (GPLv3).

## Install

1. Download `Pop3D_Instalador.exe` from the [latest release](https://github.com/Sindelitcis/pop3d/releases/latest).
2. Open it and click Next. The first time, it downloads about 4 GB and prepares the AI for your graphics card.
3. That's it. From then on, Pop3D updates itself.

> If Windows says "Windows protected your PC", click **More info** and then **Run anyway**. It shows up for new
> programs that Microsoft doesn't know yet.

## Privacy

Your movies never leave your computer. The app only sends anonymous usage statistics (graphics card, performance,
errors), and you can turn that off in Settings. Details in the [Privacy Policy](https://pop3d.quest/en/privacy.html).

## Found a problem?

[Tell us](https://github.com/Sindelitcis/pop3d/issues): what happened, your graphics card and your headset.

If Pop3D gave you a good movie night, a ⭐ helps other people find it.

## This repository

It holds the website (`docs/`, published at pop3d.quest), the scripts that build it (`site/`) and the installers in
[Releases](https://github.com/Sindelitcis/pop3d/releases). The Quest app's code is in
[pop3d-quest](https://github.com/Sindelitcis/pop3d-quest).
