<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-wordmark-dark.svg">
    <img alt="Media Enhancement" src="docs/images/logo-wordmark-light.svg" height="64">
  </picture>
</h1>

[![Download the latest release](https://img.shields.io/github/v/release/FHD81/media-enhancement?label=download&color=5E769C&style=for-the-badge)](../../releases/latest)

**Frame generation and film grain removal for MPC-HC**, on Windows 10 or 11 with an NVIDIA RTX graphics card. It turns 24 fps films into 60, 120 or 240 fps with NVIDIA Video Frame Generation, takes out film grain, sharpens, and can upscale with NVIDIA Video Super Resolution. It is a filter between LAV Video and your video renderer, not a renderer. A [converter](#converter) does the same for video files, and a [browser extension](#browser-extension) for video in Chrome, Edge, Brave and Firefox, on any graphics card with WebGPU.

https://github.com/user-attachments/assets/1b4fbe3c-7299-45dd-8be0-74865614be87

*Left: the original at 24 fps. Middle and right: Media Enhancement at 60 and 120 fps (the right strip needs a 120 Hz display).*

## Your renderer stays

- Media Enhancement sits between LAV Video and the renderer; the renderer still shows the picture, with its own settings, HDR handling and presentation. Tested with MPC Video Renderer and madVR (frames reach both on the GPU, without a copy) and with MPC-HC's EVR custom presenter.
- **Size:** **Fit the display** (the default) enlarges the video to your display with NVIDIA Video Super Resolution (bicubic where the tests found that better). **Original size** leaves scaling to your renderer; frame generation and grain removal still apply.

## Frame generation is optional

- **Match display** is on by default and fills your display's refresh rate, for example 5× for a 24 fps film on a 120 Hz display. To keep the film's own motion, move the **Frame rate** slider to **Original rate**: grain removal, sharpening and upscaling still apply. Or choose 2× to 10× yourself. **Reset** in the Media Enhancement app goes back to Match display; the same choices are in MPC-HC's Frame generation menu.
- At scene cuts and in very fast motion it shows the film's own frames instead of generated ones.
- **Ctrl+Shift+E** switches Media Enhancement on and off while a video plays (Ctrl+Alt+E if another program uses it).

## HDR

- By default, HDR10 and HLG video goes from LAV straight to your renderer, untouched: it plays as without Media Enhancement, and your renderer's HDR passthrough or tone mapping works as before.
- **Enhance HDR video** (experimental; in the Media Enhancement app, or Play › Filters › Media Enhancement › Options) adds frame generation, grain removal and upscaling to HDR10 and HLG. The picture stays 10-bit HDR and the HDR metadata goes along with every frame. On an RTX 5060, a 4K HDR10 video at 24 fps plays at 60 fps with MPC Video Renderer or madVR: at 120 fps the renderer did not show every frame, so Media Enhancement lowered the rate by itself.
- **Measured on three of Netflix's open HDR films** (Sol Levante, Chimera, Meridian): frame generation on HDR gives the same picture as on SDR, within 0.25 dB. Upscaling HDR came out up to 0.9 dB below upscaling SDR, so Enhance HDR video stays experimental and off by default. A 4K HDR film on a 4K display uses frame generation only.
- **Dolby Vision** stays with your renderer: profile 5 always goes to it untouched; with Enhance HDR video on, profiles 7 and 8 play as their HDR10 base layer.

## Download

From the [latest release](../../releases/latest) (checksums in its notes):

- **MPC-HC:** `Media-Enhancement-Setup-1.6.4.exe`. It can also install the converter.
- **Chrome, Edge, Brave:** `Media-Enhancement-Browser-1.5.4-Chrome-Edge-Brave.zip`.
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/).

## Requirements

- Windows 10 or 11, 64-bit, and about 1 GB of disk space.
- An NVIDIA RTX 20 series card or newer, with a current driver. Frame generation needs an RTX 40 or 50 series card.
- MPC-HC 2.8 or newer. Setup downloads and installs MPC-HC and the Visual C++ runtime if they are missing.

## Install and use

1. Run the installer. It is not code-signed, so Windows may warn; continue only if you downloaded it here. To add the converter, tick **Media Enhancement Converter** in Setup.
2. Open a video in MPC-HC. Media Enhancement starts by itself and chooses the settings for each video.
3. To change settings, use **Play › Filters › Media Enhancement** in MPC-HC, or the **Media Enhancement** app in the Start menu.

![The Media Enhancement control center](docs/images/control-center.png)

## Features

- **Frame generation** with NVIDIA Video Frame Generation, 2× to 10× (7× to 10× for 240 Hz displays), or matched to your display.
- **Grain removal and sharpening.** The sharpening adds no halos. For the cleanest result on a grainy film, the converter's grain removal compares each frame with its neighbours.
- **Upscaling** with NVIDIA Video Super Resolution, up to 8K.
- **Interlaced video:** turn on software deinterlacing (YADIF or BWDIF) in LAV Video's settings, and Media Enhancement enhances the deinterlaced frames.
- **Profiles:** Auto chooses Movie, TV or Anime levels for each video. Save your own as custom profiles.
- **Fits your GPU:** chooses the best settings within a GPU budget you set. Switch this off to play exactly what you chose.
- **Status:** shows what holds frame generation back, for example the display's refresh rate.
- **Experimental**, off by default: native D3D11 decoding.

**Not enhanced:** interlaced video that LAV Video does not deinterlace (your renderer deinterlaces it as before), very small or very large video, and HDR unless Enhance HDR video is on. To uninstall, use Settings › Apps › Installed apps; MPC-HC stays unless you choose to remove it.

https://github.com/user-attachments/assets/3fd3199e-ceec-4056-8556-0a1c6fc48b23

*A 720p video enlarged to 4K, shown at 200 %: bicubic left of the divider, Media Enhancement right of it.*

![Three parts of the picture, each as bicubic made it from the 720p video, as Media Enhancement made it, and in the 4K original](docs/images/upscaling-720p-to-4k.png)

*Where it gained most: bicubic, Media Enhancement and the 4K original. Over the whole picture, Media Enhancement is 1.4 dB closer to the original than bicubic.*

## Browser extension

Upscaling, frame generation and picture controls for video in web pages. It runs on the graphics card through WebGPU, so it does not need an NVIDIA card.

![The extension's popup over a video playing in Chrome](docs/images/extension.png)

**Install**

- **Chrome, Edge or Brave:** unzip the file to a folder you keep. Open `chrome://extensions` (`edge://extensions`, `brave://extensions`), switch on Developer mode, choose **Load unpacked** and select the folder.
- **Firefox:** install it from [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/). On Windows, restart Firefox once.

**Use**

- With **Auto** (the default) it switches on when a video plays with sound. Click its icon to choose **On** or **Off**, or press Alt+Shift+E.
- **Frame rate:** Match display (on by default) chooses it for your display. Move the **Frame rate** slider to choose Off or 2× to 10× yourself; **Reset** goes back to Match display. *(New in 1.5.2: before, you clicked on a row of bars.)*
- **Upscaling** to 1080p, 1440p or 4K, and **brightness, contrast, saturation and sharpness**.

**Needs** Chrome or Edge 121, Brave on Chromium 121, or Firefox 144 or newer, with WebGPU. Frame generation at 4K needs a fast graphics card.

**Not enhanced:** copy-protected video, video from another site that does not allow it, video files from your computer, HDR video and video in embedded frames. With frame generation on, the picture is about one video frame late (about 42 ms at 24 fps); the sound is not changed.

**Privacy:** the extension runs only on your computer and collects or sends no data. Auto needs access to all sites to notice playing videos; you can take that back in the browser's extension settings.

## Converter

A preview: it converts video files with the same enhancements, so the result plays anywhere. Install it with Setup (the Media Enhancement Converter option).

![The converter's window: the original frame on the left, the enhanced frame on the right, a seek bar and the settings](docs/images/converter.png)

*Shown: version 0.6.3.*

- Compare the original and the enhanced frame side by side or with a divider, and zoom in.
- Use a preset, or choose the size, upscaling, grain removal, sharpening, frame rate (Keep, 48 to 240 fps, or Double), codec and quality.
- Trim, convert 10 seconds to estimate the size and time, and use the anime mode for drawn animation.
- `MediaEnhancementConvert.exe` is the same engine for the command line. It includes FFmpeg 9.0 (LGPL 3).

## Licence and credits

You may download and use Media Enhancement free of charge. All other rights are reserved. No licence is granted to copy, modify or redistribute the program, and its source code is not published. Third-party components keep their own licences, and the NVIDIA runtime libraries are included for use with Media Enhancement only; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Sample video: *Tears of Steel*, (CC) Blender Foundation | mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).

Media Enhancement is an independent project, not affiliated with, sponsored or endorsed by NVIDIA Corporation or the MPC-HC project. NVIDIA, GeForce and RTX are trademarks or registered trademarks of NVIDIA Corporation in the United States and other countries.
