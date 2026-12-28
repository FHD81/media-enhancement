<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-wordmark-dark.svg">
    <img alt="Media Enhancement" src="docs/images/logo-wordmark-light.svg" height="64">
  </picture>
</h1>

[![Download the latest release](https://img.shields.io/github/v/release/FHD81/media-enhancement?label=download&color=5E769C&style=for-the-badge)](../../releases/latest) [![Support Media Enhancement via PayPal](https://img.shields.io/badge/Support_via_PayPal-003087?style=for-the-badge)](https://paypal.me/MediaEnhancement)

**Media Enhancement makes video smoother and sharper.** Use it in MPC-HC, VLC and PotPlayer on Windows, save enhanced video with the converter, or watch online with the desktop browser extension. All three are free.

https://github.com/user-attachments/assets/ed051010-59f1-49c5-9f5e-18cff2d9f723

[Watch the whole film in 4K on YouTube](https://youtu.be/GKFa0uvbkC8) (2 minutes)

[Download](#download) · [MPC-HC](#mpc-hc) · [VLC and PotPlayer](#vlc-and-potplayer) · [Browser extension](#browser-extension) · [Converter](#converter) · [Common questions](#good-to-know)

## What’s new

- [**Player 1.9.2 and Converter 0.8.1**](https://github.com/FHD81/media-enhancement/releases/tag/v1.9.2) fix an [Ultra motion startup error](https://github.com/FHD81/media-enhancement/issues/30) on some RTX cards. If Ultra can’t start, the player keeps the quality that was working.
- **MPC-HC** can prepare the first frames before 6× Ultra playback of 24 fps video. **VLC** handles the end of videos with audio more reliably.
- **RTX 20 and 30 series** owners can try [experimental 2× or 4× motion](#experimental-motion) on 8-bit SDR video.
- **Converter** adds an **Ultra Lite** preset for turning supported 720p60 SDR clips into 1080p120 video.
- [**Browser 1.7.2**](https://github.com/FHD81/media-enhancement/releases/tag/browser-v1.7.2) works in fullscreen on more sites. It adds live playback statistics and recovers from interruptions by showing the original video until fresh frames arrive.
- **Fast motion** looks cleaner around moving hands in my boxing tests. The quickest punches and some vertical camera moves can still show distortion.

### Other changes in 1.9

- **Ultra motion** on RTX 40 and 50 cards uses a learned model to draw the extra frames. Choose it under **Quality**.
- **Ultra upscaling** sharpens lines and textures. Choose it under **Tuning**.
- **SDR to HDR** can show ordinary video on an HDR display with brighter highlights. It’s off by default.
- **10-bit AV1** videos can now be enhanced.
- **Shortcuts** include **Ctrl+;** to switch enhancement on and off, **Ctrl+'** for the menu and **Ctrl+/** for statistics. You can change them.
- **VLC** has a Media Enhancement menu with version and update information.
- **Converter 0.8.0** introduced Ultra motion and upscaling, scheduled start, improved HDR conversion, colour and volume sliders, and options to sleep or shut down when a batch finishes.
- **Browser 1.7** introduced Ultra motion, SDR to HDR and a two-page panel.
- **Player 1.9.1** asks for administrator permission when PotPlayer is in Program Files. **Browser 1.7.1** fixed an error when enabling SDR to HDR.

https://github.com/user-attachments/assets/44ea9bd7-e2bb-4a5c-8e26-278ee7a5e707

*Ultra motion, four times slower: the 24 fps film on the left, with created frames on the right.*

https://github.com/user-attachments/assets/d2b936e5-9398-4113-b80a-1ea466f5e90b

*720p video enlarged to 4K: the ordinary way on the left, Ultra upscaling on the right. Slowed down.*

![Two eyes from Sol Levante: ordinary 4K from 720p, Ultra upscaling from 720p and the original 4K](docs/images/upscaling-720p-to-4k.png)

Previous releases · [1.9.1](https://github.com/FHD81/media-enhancement/releases/tag/v1.9.1) · [1.9](https://github.com/FHD81/media-enhancement/releases/tag/v1.9.0) · [Browser 1.7.1](https://github.com/FHD81/media-enhancement/releases/tag/browser-v1.7.1)

## Download

| Download | What it’s for |
| --- | --- |
| [**Player Setup 1.9.2**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/Media-Enhancement-Setup-1.9.2.exe) (337 MB) | MPC-HC, VLC and PotPlayer |
| [**Converter Setup 0.8.1**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/Media-Enhancement-Converter-Setup-0.8.1.exe) (371 MB) | Save enhanced files without installing the player |
| [**Chrome Web Store**](https://chromewebstore.google.com/detail/media-enhancement/ccnlamapjpmbbpbceoeknielkinaaomm) | Chrome and Brave with automatic store updates |
| [**Browser 1.7.2 ZIP**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/Media-Enhancement-Browser-1.7.2-Chrome-Edge-Brave.zip) | Manual installation in Chrome, Edge and Brave |
| [**Firefox Add-ons**](https://addons.mozilla.org/firefox/addon/media-enhancement/) · [Signed 1.7.2 XPI](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/Media-Enhancement-Browser-1.7.2-Firefox.xpi) | Firefox for desktop |

[SHA-256 checksums](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/SHA256SUMS.txt) · [Modified MPC Video Renderer source](https://github.com/FHD81/media-enhancement/releases/download/v1.9.2/MPC-Video-Renderer-0.11.2-modified-source.zip)

Store updates can arrive later than the GitHub release. If the Chrome Web Store still shows 1.7.1, use the ZIP for 1.7.2 or wait for the automatic update. Use only one copy of the extension at a time.

**Player and converter** require 64-bit Windows 10 or 11, a current NVIDIA RTX driver and about 1 GB of free space. Standard NVIDIA frame generation requires an RTX 40 or 50 card. RTX 20 and 30 cards support upscaling, sharpening and grain removal, with experimental CUDA motion available separately.

**The browser extension** also works on other compatible GPUs. Turn on graphics acceleration in your browser.

## MPC-HC

1. Close your video players and run Player Setup. Windows may warn you because the installers are unsigned. Setup can download MPC-HC if needed.
2. Open a video. Media Enhancement starts by itself and chooses the settings for each video.
3. To change something, open **Play › Filters › Media Enhancement** in MPC-HC, press **Ctrl+'**, or open the **Media Enhancement** app from the Start menu.

![The Media Enhancement menu open in MPC-HC while a film plays](docs/images/mpc-hc-menu.jpg)

If Media Enhancement is missing from that menu, close MPC-HC, open the Media Enhancement app and choose **Repair MPC-HC**.

**Your renderer stays.** Media Enhancement sits between LAV Video and your renderer, so the renderer still shows the picture with its own settings. It is tested with MPC Video Renderer and madVR.

**Updates:** the app looks for a new version when you open it, at most once in 20 hours, and only installs it when you say so. You can turn this off.

![The Media Enhancement app](docs/images/control-center.png)

## VLC and PotPlayer

**VLC:** tick **Add VLC** in Setup. You need the 64-bit version, 3.0.22 or later; Setup can install or update it for you. While a video plays, choose **View › Media Enhancement** in VLC or press **Ctrl+'**. Upscaling is left to VLC itself.

![Left: View, Media Enhancement in VLC. Right: the menu it opens](docs/images/vlc-menu.jpg)

**PotPlayer:** install the [64-bit version from Kakao](https://potplayer.tv/), close it, then tick **Add PotPlayer** in Setup or choose **PotPlayer profile** in the app. If PotPlayer is in Program Files, Windows asks for administrator permission: choose **Yes**. PotPlayer can't save other settings there; to change them for good, install it in a folder of your own. While a video plays, right-click the picture and choose **Filters › Media Enhancement**.

![The Media Enhancement menu open in PotPlayer while a film plays](docs/images/potplayer-menu.jpg)

The profile is a file named `PotPlayerMini64.ini` beside the player. If the file is already there, Setup leaves it alone. If you made your profile before 1.8.14, rename the old file and create a new one. PotPlayer also needs LAV Video (64-bit), which comes with MPC-HC.

## What it does

- **Smoother motion.** Choose 2× to 10× on supported cards or keep **Match display**, the default. A 24 fps film can play at 60, 120 or 240 fps if your GPU and screen can keep up. At scene cuts the player shows the original frames.
- **Sharper picture.** Enlarge video with NVIDIA Video Super Resolution or Ultra upscaling and sharpen fine detail.
- **HDR.** HDR10 and HLG can stay in HDR. For ordinary video in MPC-HC or PotPlayer, turn on HDR in Windows, enable **SDR to HDR** and reopen the video.
- **Old and grainy films.** Takes film grain out and keeps the detail.
- **The right settings for your card.** Setup measures your graphics card, and the app marks choices that are too much for it in red.
- **Profiles** for movies, TV and anime, chosen for each video, or your own.

https://github.com/user-attachments/assets/dfb43cef-f77e-47e0-bf3e-fa054695b08a

*San Francisco, 1906: the scan on the left, with grain removal at Ultra and created frames on the right. I left out the repeated frames of the scan first.*

## Browser extension

![The extension's panel over a video playing in Chrome](docs/images/extension.png)

**Install**

- **Chrome and Brave** · [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/media-enhancement/ccnlamapjpmbbpbceoeknielkinaaomm).
- **Chrome, Edge or Brave** · For a manual install, unzip the download to a folder you’ll keep. Open `chrome://extensions`, `edge://extensions` or `brave://extensions`. Switch on **Developer mode**, choose **Load unpacked** and select the extracted folder.
- **Firefox** · [Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/). On Windows, restart Firefox once.

**Use**

- It starts by itself when a video plays with sound. **Ctrl+;** switches it on and off, **Ctrl+'** opens the panel.
- Open **Effects** for upscaling and motion. Open **Picture** for SDR to HDR, brightness, contrast, saturation, gamma and texture.
- **Ultra motion** can reduce distortion around hands, limbs and scrolling text. It pauses if your GPU can’t keep up.
- **Effects → Motion → Live stats** shows the source, generated and output frame rates, playback speed, source drops and buffer status.
- **Fullscreen** works on more sites, including players that put just the video in fullscreen. You may see a brief skip on entry. In Firefox the original picture can show while playback controls are visible.
- **SDR to HDR** can brighten highlights on an HDR display in Chrome, Edge and Brave. The extension can’t yet preserve original 10-bit HDR10 or HLG through frame generation.

**Needs** Chrome, Edge or Brave 121 or newer, or Firefox 144 or newer. 4K video needs a fast graphics card.

**It can't enhance** copy-protected video (as on most streaming services) and players that block access to their picture.

**Privacy** · Video processing stays on your computer. Site access lets the extension find and enhance videos where you allow it to run. The manually installed Chrome, Edge and Brave version periodically checks GitHub for updates.

## Converter

Improves video files and saves them as new files. It has its own Setup and works without the player.

![The converter's window: the original and the enhanced frame side by side, the list of videos and the settings](docs/images/converter.png)

- **Presets** for 60, 120 and 240 fps, anime, grainy film, badly compressed video and old VHS tapes. Keep the size or choose 1080p, 1440p or 4K.
- **Ultra Lite** targets 1080p120 from 720p60 8-bit SDR. It selects 1080p, **Double** and Ultra Lite upscaling.
- **Repairs:** compression damage, shaky pictures, faded colours, interlaced video, black bars and noisy tape edges.
- **HDR** defaults to **Keep**. Choose **To SDR** for ordinary video or **To HDR** to save an HDR10 copy.
- **Colour and sound:** brightness, contrast, saturation, warmth and volume, clearer voices, even loudness and less noise.
- **Files:** MKV, MP4, MOV and WebM with HEVC, AV1, H.264, ProRes or FFV1.
- **For long lists:** **Start later**, skip videos that are already converted, watch a folder, and put the PC to sleep or shut it down when the list is done.
- `MediaEnhancementConvert.exe` does the same from the command line.

## Good to know

- **Dolby Vision:** profile 5 is shown by your renderer, unchanged. Profiles 7 and 8 play as HDR10. To leave all HDR untouched, switch off **Enhance HDR video** in the app.
- **madVR:** if it is installed, Setup offers to use it. Setup never downloads madVR.
- **240 Hz screens:** Setup replaces the part of MPC-HC that draws the picture with a faster version I modified, and keeps the original. Uninstalling puts it back. To keep the original, run Setup with `/norenderer240`.
- **Interlaced video** is enhanced when LAV Video deinterlaces it (YADIF or BWDIF in its settings).
- **To uninstall,** use Settings › Apps › Installed apps in Windows. MPC-HC and VLC stay unless you choose to remove them.

### Experimental motion

<details>
<summary><b>How to enable motion on RTX 20 and 30 cards</b></summary>

Both options are off by default. I haven’t verified them on physical RTX 20 or 30 cards yet. The display and GPU can limit playback speed.

- **Player** · For 8-bit SDR, select **2×** or **4×**. Under **Performance**, enable **CUDA 2× / 4× (experimental)**, click **Apply** and reopen the video. On RTX 40 or 50 cards, turn this off to return to standard generation.
- **Converter** · Choose **CUDA 2× / 4× (experimental)** and **Double** or **4×** for 8-bit SDR. Turn off temporal grain removal.
- **GPU profiles** · Turn on **Auto adjust** and **RTX 20/30 (experimental)** in the player, then click **Apply** to use a smaller GPU budget.

</details>

## Contributors

Media Enhancement began in August 2026 when [FHD81](https://github.com/FHD81) started the **Video Enhancement** project in ChatGPT to improve playback in MPC-HC. FHD81 leads and maintains the project and credits **ChatGPT** as the primary author of the original code. [Read the story](docs/behind-media-enhancement.md).

- [Claude](https://github.com/claude) contributed to earlier releases and helped publish the [first README and third-party notices](https://github.com/FHD81/media-enhancement/commit/aee00456b0e31db023f9747fd207efb8ef474692) on 9 November 2026.
- [OpenAI Codex](https://github.com/codex) contributed the independent desktop update checks, installer verification and release testing for [Player 1.8.3 and Converter 0.7.5](https://github.com/FHD81/media-enhancement/releases/tag/v1.8.3).

Thanks to [SilyNoMeta](https://github.com/SilyNoMeta/rtx-encore), [sdli1995](https://github.com/sdli1995/dlssg_for_sm86), [Nukem9](https://github.com/Nukem9/dlssg-to-fsr3), the [OptiScaler contributors](https://github.com/optiscaler/OptiScaler), [dashdogy](https://github.com/dashdogy/MFG-Unlocker) and [o5-null](https://github.com/o5-null/vs-framegen) for documenting frame generation alternatives. I used these projects as design references; none of their code or binaries are included. Ultra motion runs the network of [RIFE](https://github.com/hzwer/Practical-RIFE), and motion estimation is adapted from [OpenCV](https://github.com/opencv/opencv/blob/4.x/modules/video/src/dis_flow.cpp).

## Licence and credits

You may download and use Media Enhancement free of charge. All other rights are reserved. No licence is granted to copy, modify or redistribute the program, and its source code is not published. Third-party components keep their own licences, and the NVIDIA runtime libraries are included for use with Media Enhancement only; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Sample video: *Sol Levante* by Netflix and Production I.G, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); *Sintel*, © Blender Foundation | durian.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); *A Trip Down Market Street* (1906), public domain; StEM2 -- Copyright 2022 -- American Society of Cinematographers -- All rights reserved. I cropped, enlarged and slowed down the clips and added frames.

Media Enhancement is an independent project, not affiliated with, sponsored or endorsed by NVIDIA Corporation or the makers of MPC-HC, VLC or PotPlayer. NVIDIA, GeForce and RTX are trademarks or registered trademarks of NVIDIA Corporation in the United States and other countries.
