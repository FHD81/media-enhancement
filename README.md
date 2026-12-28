<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-wordmark-dark.svg">
    <img alt="Media Enhancement" src="docs/images/logo-wordmark-light.svg" height="64">
  </picture>
</h1>

[![Download the latest release](https://img.shields.io/github/v/release/FHD81/media-enhancement?label=download&color=5E769C&style=for-the-badge)](../../releases/latest) [![Support Media Enhancement via PayPal](https://img.shields.io/badge/Support_via_PayPal-003087?style=for-the-badge)](https://paypal.me/MediaEnhancement)

**Media Enhancement makes video smoother and sharper on Windows 10 and 11 with an NVIDIA RTX graphics card.** It works inside MPC-HC, VLC and PotPlayer, in your browser, and as a converter for video files. It is free.

https://github.com/user-attachments/assets/ed051010-59f1-49c5-9f5e-18cff2d9f723

[Watch the whole film in 4K on YouTube](https://youtu.be/GKFa0uvbkC8) (2 minutes)

[Download](#download) · [MPC-HC](#mpc-hc) · [VLC and PotPlayer](#vlc-and-potplayer) · [Browser extension](#browser-extension) · [Converter](#converter) · [Common questions](#good-to-know)

## New in 1.9

- **Ultra motion** for RTX 40 and 50 cards: a learned model draws the created frames, so arms, hands and scrolling text keep their shape. Choose it under **Quality**.
- **Ultra upscaling:** our own network, with sharper lines and texture. Choose it under **Tuning**.
- **HDR picture:** ordinary video shown in HDR on an HDR display, with sliders. It is off until you turn it on.
- **10-bit AV1** video is enhanced.
- **New shortcuts:** **Ctrl+;** on and off, **Ctrl+'** menu, **Ctrl+/** statistics. You can choose your own.
- **VLC** has a Media Enhancement menu, with the version and updates.
- **Converter 0.8.0:** Ultra motion and upscaling, scheduled start, better ordinary-to-HDR conversion, colour and volume sliders, sleep or shut down when the list is done, and a new window.
- **Browser 1.7:** Ultra motion, HDR picture and a panel with two pages.
- **1.9.1:** the app asks for administrator permission when PotPlayer is in Program Files. **Browser 1.7.1** fixes an error at the start of HDR picture.

https://github.com/user-attachments/assets/44ea9bd7-e2bb-4a5c-8e26-278ee7a5e707

*Ultra motion, four times slower: the 24 fps film on the left, with created frames on the right.*

https://github.com/user-attachments/assets/d2b936e5-9398-4113-b80a-1ea466f5e90b

*720p video enlarged to 4K: the ordinary way on the left, Ultra upscaling on the right. Slowed down.*

![Two eyes from Sol Levante: ordinary 4K from 720p, Ultra upscaling from 720p and the original 4K](docs/images/upscaling-720p-to-4k.png)

[1.9.1](https://github.com/FHD81/media-enhancement/releases/tag/v1.9.1) · [1.9](https://github.com/FHD81/media-enhancement/releases/tag/v1.9.0) · [Browser 1.7.1](https://github.com/FHD81/media-enhancement/releases/tag/browser-v1.7.1)

## Download

| | What it is for |
| --- | --- |
| [**Media Enhancement Setup 1.9.1**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.1/Media-Enhancement-Setup-1.9.1.exe) (311 MB) | MPC-HC, VLC and PotPlayer |
| [**Converter Setup 0.8.0**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.1/Media-Enhancement-Converter-Setup-0.8.0.exe) (368 MB) | Converting video files. Works without the player |
| [**Chrome Web Store**](https://chromewebstore.google.com/detail/ccnlamapjpmbbpbceoeknielkinaaomm) | Video on the web, in Chrome |
| [**Browser 1.7.1 for Chrome, Edge and Brave (manual installation)**](https://github.com/FHD81/media-enhancement/releases/download/v1.9.1/Media-Enhancement-Browser-1.7.1-Chrome-Edge-Brave.zip) | Video on the web |
| [**Firefox Add-ons**](https://addons.mozilla.org/firefox/addon/media-enhancement/) | Video on the web, in Firefox |

[Checksums](https://github.com/FHD81/media-enhancement/releases/download/v1.9.1/SHA256SUMS.txt) for all files.

**You need** Windows 10 or 11 (64-bit), an NVIDIA RTX card with a current driver, and about 1 GB of free space. Creating extra frames in the players needs an RTX 40 or 50 card. Upscaling, sharpening and grain removal also work on RTX 20 and 30 cards. The browser extension works on other modern graphics cards too.

## MPC-HC

1. Close your video players and run the Setup. Windows may warn you because the installer isn't signed. Setup can download MPC-HC for you if you don't have it.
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

- **Smoother motion.** Creates extra frames, 2× to 10×, or as many as your screen can show (**Match display**, the default). A 24 fps film can play at 60, 120 or 240 fps. At scene cuts it shows the film's own frames.
- **Sharper picture.** Enlarges video to your screen with NVIDIA Video Super Resolution or Ultra upscaling, up to 8K, and sharpens fine detail without halos.
- **HDR.** HDR10 and HLG videos are enhanced and stay HDR. **HDR picture** shows ordinary video in HDR; it needs HDR turned on in Windows.
- **Old and grainy films.** Takes film grain out and keeps the detail.
- **The right settings for your card.** Setup measures your graphics card, and the app marks choices that are too much for it in red.
- **Profiles** for movies, TV and anime, chosen for each video, or your own.

https://github.com/user-attachments/assets/dfb43cef-f77e-47e0-bf3e-fa054695b08a

*San Francisco, 1906: the scan on the left, with grain removal at Ultra and created frames on the right. I left out the repeated frames of the scan first.*

## Browser extension

![The extension's panel over a video playing in Chrome](docs/images/extension.png)

**Install**

- **Chrome:** [install it from the Chrome Web Store](https://chromewebstore.google.com/detail/ccnlamapjpmbbpbceoeknielkinaaomm).
- **Chrome, Edge or Brave (manual installation):** unzip the download to a folder you keep. Open `chrome://extensions` (`edge://extensions`, `brave://extensions`), switch on **Developer mode**, choose **Load unpacked** and select the folder.
- **Firefox:** [install it from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/). On Windows, restart Firefox once. A new version appears there as soon as Mozilla has checked it.

**Use**

- It starts by itself when a video plays with sound. **Ctrl+;** switches it on and off, **Ctrl+'** opens the panel.
- The first page has upscaling, sharpness and extra frames. The **Picture** page has HDR picture, brightness, contrast, saturation, gamma and a second sharpness for texture.
- **Ultra motion** keeps hands, limbs and scrolling text in shape. It pauses by itself if your graphics card can't keep up.
- **HDR picture** works in Chrome, Edge and Brave on an HDR display.

**Needs** Chrome, Edge or Brave 121 or newer, or Firefox 144 or newer. 4K video needs a fast graphics card.

**It can't enhance** copy-protected video (as on most streaming services) and players that block access to their picture.

**Privacy:** the extension runs only on your computer and collects nothing. The manually installed Chrome, Edge and Brave copy asks GitHub for a new version at most once a day.

## Converter

Improves video files and saves them as new files. It has its own Setup and works without the player.

![The converter's window: the original and the enhanced frame side by side, the list of videos and the settings](docs/images/converter.png)

- **Presets** for 60, 120 and 240 fps, anime, grainy film, badly compressed video and old VHS tapes. Keep the size or choose 1080p, 1440p or 4K.
- **Repairs:** compression damage, shaky pictures, faded colours, interlaced video, black bars and noisy tape edges.
- **HDR:** keep it, turn it into ordinary video, or turn ordinary video into HDR10.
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

<details>
<summary><b>Experimental: RTX 20 and 30 cards</b></summary>

NVIDIA's frame generation needs an RTX 40 or 50 card. For older cards there are two experiments, both off by default. I tested them only on an RTX 5090, so your reports from an RTX 20 or 30 card help a lot.

- **CUDA motion 2×** doubles the frame rate of ordinary 8-bit video. Set the frame rate to **2×**, open **GPU** in the app, tick **CUDA motion 2x (experimental)**, click **Apply** and open the video again.
- **RTX 20/30 profiles** keep the graphics card's work within a smaller limit. Open **GPU**, turn on **Adjust to the GPU automatically**, tick **RTX 20/30 profiles (experimental)** and click **Apply**.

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
