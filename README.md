<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-wordmark-dark.svg">
    <img alt="Media Enhancement" src="docs/images/logo-wordmark-light.svg" height="64">
  </picture>
</h1>

[![Download the latest release](https://img.shields.io/github/v/release/FHD81/media-enhancement?label=download&color=5E769C&style=for-the-badge)](../../releases/latest) [![Support Media Enhancement via PayPal](https://img.shields.io/badge/Support_via_PayPal-003087?style=for-the-badge)](https://paypal.me/MediaEnhancement)

**Media Enhancement makes video smoother and sharper on Windows 10 and 11 with an NVIDIA RTX graphics card.** In MPC-HC it works between LAV Video and your renderer. On supported cards, NVIDIA Video Frame Generation can bring 24 fps films up to 60, 120 or 240 fps. It can also reduce film grain, sharpen details and upscale video with NVIDIA Video Super Resolution.

[Player Setup](#download) includes optional [VLC and PotPlayer integrations](#vlc-and-potplayer). The [standalone converter](#converter) can run independently. For video on the web, the [browser extension](#browser-extension) uses WebGPU in Chrome, Edge, Brave and Firefox.

https://github.com/user-attachments/assets/dbe06ab7-cee9-4ab2-b23c-7be3d4e8ba22

*Under a minute, sound on: smoother motion, a cleaner picture and a sharper one, each beside the original. 120 fps here, best on a 120 Hz or faster display; [in 4K on YouTube](https://youtu.be/lxDA9dlAr_A) at 60 fps.*

https://github.com/user-attachments/assets/6bc2cf64-2118-41d8-87b4-fc01a6df0cc5

*Anime, under a minute, sound on: Sol Levante at its own 24 fps and then at 120 fps, slowed down side by side, and 720p anime enlarged to 4K. 120 fps here; [in 4K on YouTube](https://youtu.be/pabxVnIvfc8) at 60 fps.*

## Your MPC-HC renderer stays

- Media Enhancement sits between LAV Video and the renderer; the renderer still shows the picture, with its own settings, HDR handling and presentation. Tested with MPC Video Renderer and madVR (frames reach both on the GPU, without a copy) and with MPC-HC's EVR custom presenter.
- **madVR:** if madVR is installed, Setup offers to make it MPC-HC's renderer, and puts MPC Video Renderer back if you untick it or uninstall. Setup never downloads or installs madVR.
- **Size:** **Fit the display** (the default) enlarges the video to your display with NVIDIA Video Super Resolution (bicubic where the tests found that better). **Original size** leaves scaling to your renderer; frame generation and grain removal still apply.

## Frame generation is optional

https://github.com/user-attachments/assets/6df092f5-0464-4eb7-8e3f-647a200d99b1

*One picture in three bands: the original at 24 fps on the left, Media Enhancement at 60 fps in the middle and at 120 fps on the right (the right band needs a 120 Hz display). Tears of Steel, a tracking shot along a canal.*

- **Match display** is on by default and fills your display's refresh rate, for example 5× for a 24 fps film on a 120 Hz display. To keep the film's own motion, move the **Frame rate** slider to **Original rate**: grain removal, sharpening and upscaling still apply. Or choose 2× to 10× yourself. **Reset** in the Media Enhancement app goes back to Match display; the same choices are in MPC-HC's Frame generation menu.
- At scene cuts and in very fast motion it shows the film's own frames instead of generated ones.
- **Ctrl+Shift+E** switches Media Enhancement on and off while a video plays (Ctrl+Alt+E if another program uses it).

## HDR

- **HDR10 and HLG are enhanced by default:** frame generation, grain removal, upscaling and sharpening, in 10-bit. The picture stays HDR, the HDR metadata goes along with every frame, and your renderer's HDR passthrough or tone mapping works as before. On an RTX 5060, a 4K HDR10 video at 24 fps plays at 60 fps with MPC Video Renderer or madVR: at 120 fps the renderer did not show every frame, so Media Enhancement lowered the rate by itself.
- **Measured on three of Netflix's open HDR films** (Sol Levante, Chimera, Meridian), against the same films in SDR: frame generation on HDR gives the same picture as on SDR within 0.25 dB; upscaling comes within 0.2 dB of SDR or better (up to 1.5 dB closer to the 4K master); and upscaling with sharpening now meets the same measured rules as SDR on all three films (PSNR within 0.3 dB, SSIM within 0.005, edges within 0.03), both on the HDR signal and on a tone-mapped picture. Sharpening on HDR works on the light as it is shown, and holds back the highlights so they are not sharpened harder than the rest. A 4K HDR film on a 4K display uses frame generation only.
- **To leave HDR untouched**, switch off **Enhance HDR video** in the Media Enhancement app (or Play › Filters › Media Enhancement › Options): HDR then goes from LAV straight to your renderer, as without Media Enhancement.
- **Dolby Vision:** profile 5 always goes to your renderer untouched. With Enhance HDR video on (the default), profiles 7 and 8 play as their HDR10 base layer; switch it off to keep Dolby Vision for a renderer that shows it.

## Download

[Desktop installers and checksums](https://github.com/FHD81/media-enhancement/releases/tag/v1.8.14) · [Browser downloads and checksums](https://github.com/FHD81/media-enhancement/releases/tag/v1.6.27)

- [**Player 1.8.14**](https://github.com/FHD81/media-enhancement/releases/download/v1.8.14/Media-Enhancement-Setup-1.8.14.exe) (278 MB) includes the MPC-HC filter, the control center, the optional VLC plug-in and the PotPlayer profile.
- [**Standalone Converter 0.7.7**](https://github.com/FHD81/media-enhancement/releases/download/v1.8.14/Media-Enhancement-Converter-Setup-0.7.7.exe) (353 MB) includes the desktop app, command-line engine, FFmpeg 9.1 libraries and a separate NVIDIA runtime. It works without the player.
- [**Browser extension 1.6.27 for Chrome, Edge and Brave**](https://github.com/FHD81/media-enhancement/releases/download/v1.6.27/Media-Enhancement-Browser-1.6.27-Chrome-Edge-Brave.zip)
- [**Firefox 1.6.27, signed by Mozilla**](https://github.com/FHD81/media-enhancement/releases/download/v1.6.27/Media-Enhancement-Browser-1.6.27-Firefox.xpi) (11.5 MB) is also available from [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/). Both downloads contain the same signed extension.

## What changed

- **Player 1.8.14** can play 60 fps video at a smooth 240 fps in MPC-HC, VLC and PotPlayer on a fast PC with a 240 Hz screen (tested on an RTX 5090). PotPlayer now works with more videos, including HEVC and HDR. The app has the right size on every screen, and you can resize it with **Ctrl** and **+** or **-**.
- **Converter 0.7.7** has the right size on every screen too, and resizes the same way.
- [**Browser 1.6.27**](https://github.com/FHD81/media-enhancement/releases/tag/v1.6.27) shows fast arms and hands more cleanly, starts more reliably and tells you why if your browser can't run it.
- Press **Ctrl+Shift+S** for statistics in Converter or in the focused MPC-HC window with the control center open.

## Requirements

- Windows 10 or 11, 64-bit, and about 1 GB of disk space.
- An NVIDIA RTX 20 series card or newer, with a current driver. Live NVIDIA Video Frame Generation in MPC-HC requires an RTX 40 or 50 series card.
- For MPC-HC, use version 2.8 or newer. Setup can download MPC-HC and the Visual C++ runtime if needed. See [VLC and PotPlayer](#vlc-and-potplayer) for the other player requirements.

### Experimental CUDA motion 2x

Select **2×** as the frame rate in Media Enhancement. Open **GPU**, check **CUDA motion 2x (experimental)** and click **Apply**. Reopen a video in MPC-HC and check the live status for **CUDA motion 2x**. A 24 fps clip can run at 48 fps if the display and GPU budget allow. The option starts off. Clear it to restore normal processing.

The player estimates motion in both directions from the decoded video and synthesizes the midpoint on the GPU. It keeps source pixels where motion is unreliable and uses source frames across detected cuts. Fast hands, thin outlines and occlusions can still show artifacts. This mode is for **fixed 2× and 8-bit SDR only**. It also runs on RTX 40/50 for comparison. Other multipliers, Match Display and 10-bit video retain the standard behavior.

This is an independent CUDA implementation. It does not unlock DLSS, Multi Frame Generation or [NVIDIA VFG](https://docs.nvidia.com/maxine/vfx/latest/Filters/VideoFrameGeneration.html). No proxy DLL or driver modification is required. **Physical RTX 20 and 30 Series testing is pending.** Playback testing used an RTX 5090.

### Experimental RTX 20 and 30 Series profiles

Player 1.8.14 includes two optional profiles for GeForce RTX 20 and 30 Series cards. They are **off by default**. In Media Enhancement, open **GPU**, enable **Adjust to the GPU automatically**, check **RTX 20/30 profiles (experimental)** and click **Apply**. Start playback in MPC-HC and look for the profile name in the live status. To opt out, clear the checkbox and click **Apply**.

- **RTX Balanced** caps the GPU processing budget at 55% of the time between source frames.
- **RTX Performance** lowers that cap to 45% and can reduce optional picture effects on smaller cards or under load.

The player keeps any lower budget you set. It selects the profile locally using the GPU model, available memory and, when available, load and temperature. In simulation, an RTX 3080 selected Balanced with resources available and switched to Performance under load. **Testing on physical RTX 20 and 30 Series cards is still pending.**

These profiles do not enable live 2× to 10× frame generation on those cards. See [NVIDIA’s Video Effects SDK support table](https://docs.nvidia.com/maxine/vfx/latest/WindowsVFXSDK/PerformanceReference.html).

Guided conversion with NVIDIA Optical Flow at 2× and 4× remains in development. Converter 0.7.7 uses NVIDIA Optical Flow for stabilization. Its experimental CUDA 2× interpolation is a separate feature.

## Install and use

1. Close your video players and run [Player Setup](#download). Windows may warn because the installers are unsigned. To add the converter, select **Media Enhancement Converter**. Setup checks for the matching installer beside it before downloading from GitHub and verifies its checksum. You can also choose **Get the converter** later in the control center.
2. Open a video in MPC-HC. Media Enhancement starts by itself and chooses the settings for each video. If Media Enhancement is missing from **Play › Filters**, close MPC-HC and open the Media Enhancement app. Choose **Repair MPC-HC** if shown. If `mpc-hc64.ini` is in Program Files, approve the Windows prompt with the same account if asked. Check the path and choose **Yes** only for your original installation. The change applies to everyone using that profile. Then reopen MPC-HC and play the video again. If repair stops, check for a locked, read-only or conflicting profile. You can leave the original file and its permissions in place.
3. To change settings, use **Play › Filters › Media Enhancement** in MPC-HC, or the **Media Enhancement** app in the Start menu.

   ![The Media Enhancement menu open in MPC-HC while a film plays](docs/images/mpc-hc-menu.jpg)

   *MPC-HC: **Play > Filters > Media Enhancement**.*

4. **Updates** are checked separately for the player and Converter. The installed apps check GitHub when opened, with 20 hours between successful automatic checks. You can also choose **Check for updates** or turn automatic checks off in either app. Choose **Install** to download and verify the installer, then follow Setup. Close MPC-HC before a player update. Finish conversion jobs and stop watching folders before updating Converter.

### VLC and PotPlayer

**VLC** — Select **Add VLC** for 64-bit VLC 3.x, version 3.0.22 or later. If VLC is missing or older, Setup asks before installing or updating to 3.0.24. Removing the plug-in leaves VLC installed. Upscaling is left to VLC. Early frame drops are still possible when 4K60 playback starts.

**PotPlayer**

1. Install the [64-bit player from Kakao](https://potplayer.tv/) in a separate folder you can write to. The profile requires LAV Video x64, which can come from MPC-HC.
2. Close PotPlayer. Select **Add PotPlayer** in Setup or **PotPlayer profile** in the control center. Confirm the paths and choose **Create profile**.
3. The tool creates `PotPlayerMini64.ini` beside the player. It refuses to overwrite an existing INI. PotPlayer uses this file in preference to registry settings. To undo the change, close PotPlayer and rename the generated file before uninstalling Media Enhancement.

It works with H.264, HEVC, VP9, DivX and XviD videos, including HDR10. I haven't tested streaming. If you made a profile before 1.8.14, rename the old INI file and create a new one.

To change settings while a video plays, right-click the picture and choose **Filters > Media Enhancement**.

![The Media Enhancement menu open in PotPlayer while a film plays](docs/images/potplayer-menu.jpg)

*PotPlayer: right-click, then **Filters > Media Enhancement**.*

### Upgrading

Close the players and let conversions finish. If you already have both installers, keep them together. Users on Converter 0.7.4 or earlier can run [Converter 0.7.7 Setup](https://github.com/FHD81/media-enhancement/releases/download/v1.8.14/Media-Enhancement-Converter-Setup-0.7.7.exe) to enable independent update checks.

After upgrading, press **Ctrl+Shift+S** to show or hide statistics in Converter. To use the shortcut during playback, keep the Media Enhancement control center open and give MPC-HC focus.

![The Media Enhancement control center](docs/images/control-center.png)

## Features

- **Frame generation** with NVIDIA Video Frame Generation, 2× to 10× (7× to 10× for 240 Hz displays), or matched to your display. With **High** chosen and a rate where High for every frame does not fit, the frames nearest the middle of each pair are made at High and the others at Medium, both at once on the graphics card.
- **Grain removal and sharpening.** Grain removal compares each frame with the frames before it and keeps fine detail. It measures the grain at every brightness level, so it also takes out real film grain, which is stronger in bright areas. At Medium and High, a second step cleans the flat parts of the picture, where grain shows most; **Ultra** goes past the detail limit for the cleanest picture, for very grainy films. Sharpening raises fine detail with no halos and leaves grain alone.
- **Upscaling** with NVIDIA Video Super Resolution, up to 8K.
- **Interlaced video:** turn on software deinterlacing (YADIF or BWDIF) in LAV Video's settings, and Media Enhancement enhances the deinterlaced frames.
- **Profiles:** Auto chooses Movie, TV or Anime levels for each video. Save your own as custom profiles.
- **Fits your GPU:** chooses the best settings within a GPU budget you set (up to 100 %). Setup measures what each effect costs on your graphics card (upscaling, grain removal, sharpening, frame generation and the copies to and from the card), and the settings show what fits on your PC. Switch this off to play exactly what you chose.
- **Status:** shows what holds frame generation back, for example the display's refresh rate.
- **Native D3D11 decoding** (on by default): frames stay on the graphics card from LAV Video's decoder through Media Enhancement to your renderer, without a copy through system memory.

**Not enhanced:** interlaced video that LAV Video does not deinterlace (your renderer deinterlaces it as before), very small or very large video, and HDR while Enhance HDR video is off. To uninstall, use Settings › Apps › Installed apps; MPC-HC stays unless you choose to remove it.

https://github.com/user-attachments/assets/8b7690f7-2477-4c74-a538-8202a28b7e95

*A Trip Down Market Street (1906), a 4K film scan, shown at 200 %: the original on the left, grain removal Medium in the middle and Ultra on the right (version 1.6.7).*

https://github.com/user-attachments/assets/3fd3199e-ceec-4056-8556-0a1c6fc48b23

*A 720p video enlarged to 4K, shown at 200 %: bicubic left of the divider, Media Enhancement right of it.*

![Three parts of the picture, each as bicubic made it from the 720p video, as Media Enhancement made it, and in the 4K original](docs/images/upscaling-720p-to-4k.png)

*Where it gained most: bicubic, Media Enhancement and the 4K original. Over the whole picture, Media Enhancement is 1.4 dB closer to the original than bicubic.*

## Browser extension

[Firefox release notes](https://addons.mozilla.org/firefox/addon/media-enhancement/versions/) · [GitHub release notes](https://github.com/FHD81/media-enhancement/releases/tag/v1.6.27)

WebGPU handles upscaling and frame generation on supported graphics cards. For brightness, contrast, saturation and gamma alone, select 1× and turn off sharpening and upscaling. **Picture controls only** uses browser filters and keeps the original video playing.

![The extension's popup over a video playing in Chrome](docs/images/extension.png)

**Install**

- **Chrome, Edge or Brave:** unzip the file to a folder you keep. Open `chrome://extensions` (`edge://extensions`, `brave://extensions`), switch on Developer mode, choose **Load unpacked** and select the folder.
- **Firefox** — [Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/media-enhancement/) or [download the signed XPI from GitHub](https://github.com/FHD81/media-enhancement/releases/download/v1.6.27/Media-Enhancement-Browser-1.6.27-Firefox.xpi) and open it in Firefox. On Windows, restart Firefox once.
- **Updates:** Firefox updates it from Firefox Add-ons. From 1.6.2 the Chrome, Edge and Brave copy checks GitHub at most once a day; when a newer version is out, its icon shows a green dot and the popup offers **Download**. Unzip the download over the same folder, then press **Reload** in the popup.

**Use**

- **Auto** starts when a visible video plays with sound. For a muted video, choose **On** in the popup or press Alt+Shift+E. After updating an unpacked extension, refresh any open video tabs.
- **Frame rate:** Match display (on by default) chooses it for your display. Move the **Frame rate** slider to choose Off or 2× to 10× yourself; **Reset** goes back to Match display.
- Its frame generation keeps the halo small around objects that move across the picture: what a moving object covers or uncovers is drawn from the frame that shows it.
- **Max FPS** works with **Match display**. Choose 60, 90, 120, 144 or 165 under **Frame generation**. **No limit** is the default. The extension saves the setting locally. Selecting a fixed multiplier ignores the limit. Actual output can be lower depending on the video, display and GPU.
- **Detect scene cuts** is on by default. In **Frame generation**, turn it off to keep interpolating through scene cuts and fast motion. The extension saves your choice. Turn it back on if you see blending or ghosting.
- **Learned motion** uses RIFE 4.25 to help with fast hands, thin outlines and other difficult movement. It is on by default and can pause if the GPU falls behind. Firefox can restore it at a stable lower rate. Sustained 4× playback still depends on the video, GPU and display.
- **Upscaling** to 1080p, 1440p or 4K, and **brightness, contrast, saturation, gamma and sharpness**.

**Needs** Chrome or Edge 121, Brave on Chromium 121, or Firefox 144 or newer. Upscaling, sharpening and frame generation require WebGPU. Frame generation at 4K needs a fast graphics card. Learned motion needs up to 0.9 GB more graphics memory (for 1080p and 4K video).

**Playback limits** include copy-protected video, players that block access to frames, local video files and HDR video. All four browsers can enhance eligible videos in permitted frames and open shadow roots. Closed shadow roots remain inaccessible. Frame generation adds about one video frame of delay to the picture (42 ms at 24 fps), or two frames with Learned motion (83 ms). Audio timing is unchanged.

**Privacy:** the extension runs only on your computer and collects no data. The Chrome, Edge and Brave copy asks GitHub (api.github.com) for the latest release at most once a day and sends nothing else. Auto needs access to all sites to notice playing videos; you can take that back in the browser's extension settings.

## Converter

The standalone converter applies enhancements to video files and can restore old or damaged footage. It has its own installer, Start menu entry and Windows uninstall option. If you already downloaded both installers, keep them together in the same folder. Player Setup can use the matching local converter installer after verifying its checksum.

![The converter's window: the original and the enhanced frame side by side, a seek bar and the list of videos](docs/images/converter.png)

*Shown: version 0.7.7 with the 60 fps preset.*

- **Presets** include 60, 120 and 240 fps, Anime, Clean grain, Recover and VHS. Keep the source size or choose 1080p, 1440p or 4K. For frame rate, keep the original, select a fixed rate or choose Double through 10×.
- **Motion** defaults to High. Low reduces the GPU workload. Turn off **Hold fast motion** to keep generating frames during fast movement while retaining scene-cut protection.
- **Experimental CUDA 2×** requires 8-bit SDR with scene detection on and temporal grain removal off. Use standard processing for HDR and 10-bit video. Physical RTX 20 and 30 Series verification is pending.
- **Restoration:** compression cleanup, cropping of black bars and a tape's noisy edges, a colour and level fix for faded blacks and colour casts, and stabilizing on NVIDIA's optical flow. Interlaced video is deinterlaced (automatically, or by the field order you choose), and 4:3 video is kept, put in a 16:9 frame or cropped.
- **HDR** is preserved by default. Converter warns if decoded HDR10 mastering data conflicts with the container and uses the decoded values. You can also convert HDR to BT.709 SDR or SDR to HDR10 with NVIDIA TrueHDR.
- **Formats:** MKV, MP4, MOV and WebM; HEVC, AV1, H.264, ProRes and FFV1; sound kept or as AAC, Opus or FLAC, with noise cleanup, clearer voices and even loudness if you like.
- **Workflow:** a target file size, a watch folder, resume after a stop, a before-and-after video, and a preview you can pan and zoom, side by side or with a divider. Trim, and convert 10 seconds to estimate the size and time.
- `MediaEnhancementConvert.exe` runs the same engine from the command line. Converter uses [FFmpeg 9.1 shared libraries under LGPL v3](THIRD-PARTY-NOTICES.md#converter-076-and-ffmpeg).

## Contributors

Media Enhancement began in August 2026 when [FHD81](https://github.com/FHD81) started the **Video Enhancement** project in ChatGPT to improve playback in MPC-HC. FHD81 leads and maintains the project and credits **ChatGPT** as the primary author of the original code.

- [Claude](https://github.com/claude) contributed to earlier releases and helped publish the [first README and third-party notices](https://github.com/FHD81/media-enhancement/commit/aee00456b0e31db023f9747fd207efb8ef474692) on 9 November 2026.
- [OpenAI Codex](https://github.com/codex) contributed the independent desktop update checks, installer verification and release testing for [Player 1.8.3 and Converter 0.7.5](https://github.com/FHD81/media-enhancement/releases/tag/v1.8.3).

Thanks to [SilyNoMeta](https://github.com/SilyNoMeta/rtx-encore), [sdli1995](https://github.com/sdli1995/dlssg_for_sm86), [Nukem9](https://github.com/Nukem9/dlssg-to-fsr3), the [OptiScaler contributors](https://github.com/optiscaler/OptiScaler), [dashdogy](https://github.com/dashdogy/MFG-Unlocker) and [o5-null](https://github.com/o5-null/vs-framegen) for documenting frame generation alternatives. I used these projects as design references. The player uses its existing DIS motion estimator, adapted from [OpenCV](https://github.com/opencv/opencv/blob/4.x/modules/video/src/dis_flow.cpp), with a new CUDA interpolation pass. No third-party unlocker code or binaries are included.

## Licence and credits

You may download and use Media Enhancement free of charge. All other rights are reserved. No licence is granted to copy, modify or redistribute the program, and its source code is not published. Third-party components keep their own licences, and the NVIDIA runtime libraries are included for use with Media Enhancement only; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Sample video: *Tears of Steel*, (CC) Blender Foundation | mango.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); *Sintel*, (CC) Blender Foundation | durian.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); *A Trip Down Market Street* (1906), public domain; *Sol Levante*, Netflix, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Media Enhancement is an independent project, not affiliated with, sponsored or endorsed by NVIDIA Corporation or the makers of MPC-HC, VLC or PotPlayer. NVIDIA, GeForce and RTX are trademarks or registered trademarks of NVIDIA Corporation in the United States and other countries.
