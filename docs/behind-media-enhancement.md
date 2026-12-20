# Behind Media Enhancement

[← My Story](https://github.com/FHD81) · [Project page](../README.md) · [Download Media Enhancement](https://github.com/FHD81/media-enhancement/releases/latest)

## How It Started

Some of my friends had old VHS recordings and footage from camcorders that used videotapes. A few of the digital copies were running at just 15 fps.

They wanted to improve the picture quality, smooth out the movement and save an enhanced copy they could watch on practically any device.

That was the original idea behind the standalone **Converter**.

![Media Enhancement Converter showing the original and enhanced footage with a movable divider](images/converter.png)

*The standalone Converter with a side-by-side preview of the original and enhanced footage.*

Working with older recordings introduced an entirely different set of challenges. I could double the frame rate and still end up with a shaky picture, faded colors and a strip of noise along the bottom of the screen.

That's why the Converter eventually grew to include a dedicated VHS preset, stabilization, deinterlacing, color correction, compression cleanup and the ability to crop damaged edges.

By the time I started publishing on GitHub in November 2026, I already had a working prototype with a graphical interface and NVIDIA Optical Flow (NvOFFRUC) integration.

I had spent months experimenting with different approaches, including VapourSynth, RIFE, TensorRT and NVIDIA's frame generation technologies.

The [first public version](https://github.com/FHD81/media-enhancement/blob/aee00456b0e31db023f9747fd207efb8ef474692/README.md) offered 2×, 3× and 4× frame generation, along with the option to match the display's refresh rate.

There was still plenty of room for improvement.

## Building with AI

I'm quite open about how Media Enhancement was developed.

I originally created a project in ChatGPT called **Video Enhancement**, where I began describing what I wanted to accomplish. ChatGPT wrote most of the original code.

My involvement consisted of deciding what the application should do, testing builds on my own hardware, identifying problems, providing screenshots and examples, researching alternative solutions and determining whether the results were actually worth keeping.

Sometimes an improvement on paper made the viewing experience worse.

Over time, I started working with several AI tools, each contributing to different parts of the project.

| Tool | How I use it |
|---|---|
| **ChatGPT** | Original development, research, feature design and troubleshooting. |
| **OpenAI Codex** | Code changes, debugging, automation, installer verification and release testing. |
| **Claude** | Complex engineering problems, performance improvements, code reviews and development. |
| **Qwen 3.8 27B** | Local analysis, code assistance and visual quality checks. |
| **Ollama** | Running AI models locally on my hardware. |
| **GitHub** | Publishing releases, documentation, issue tracking and community feedback. |

One of my priorities throughout development was keeping MPC-HC intact. Media Enhancement operates as an external DirectShow filter between the video decoder and renderer, allowing me to continue using my favorite player.

The browser extension presented a different challenge. I used WebGPU to bring video enhancement directly into supported browsers, which also made it possible for people without NVIDIA graphics cards to benefit from some of the same features.

![Media Enhancement browser extension controls over a video in Chrome](images/extension.png)

*The browser extension running in Chrome.*

## Meet RIG

Eventually, I moved development to my main PC, which I call **RIG**.

| | Original media center | RIG |
|---|---|---|
| Graphics card | NVIDIA RTX 5060 | NVIDIA RTX 5090 |
| Display | 120 Hz TV | 240 Hz monitor |
| Primary purpose | Personal viewing | Development and testing |
| Frame generation progression | Up to 4× manually | Up to 10× manually |

Having a 240 Hz display brought me back to the very question that started this project.

If I could improve the playback of a 24 fps movie on a 120 Hz TV, how far could I take it on a 240 Hz monitor?

That's how frame generation progressed from 4× to 6× and eventually **10×**, allowing 24 fps content to reach 240 fps under suitable conditions.

The additional computing power and 32 GB of video memory also gave me the opportunity to introduce local AI models and more extensive quality testing.

### My development and testing tools

As the project grew, so did the collection of tools I used to develop, measure and evaluate it.

| Technology | Purpose |
|---|---|
| NVIDIA Video Effects SDK | Video Super Resolution and frame generation |
| NVIDIA Optical Flow | Motion estimation and stabilization |
| Direct3D 11 | Direct GPU processing and rendering |
| CUDA | GPU acceleration and experimental interpolation |
| RIFE | AI-based frame interpolation |
| TensorRT | Accelerating neural network inference |
| VapourSynth | Early video processing experiments |
| DirectShow | Integration with media players |
| WebGPU and WGSL | Browser-based video enhancement |
| FFmpeg and ffprobe | Video conversion, encoding and file analysis |
| OpenCV | Motion analysis and image comparisons |
| Python and PowerShell | Automation, testing and diagnostic scripts |
| PresentMon | Frame presentation and performance measurements |
| Playwright | Automated browser testing |
| Pillow | Image processing and comparison sheets |
| SeedVR2 7B INT8 | Separate local video restoration experiments |
| ComfyUI | Local AI media workflows |
| PSNR and SSIM | Measuring differences between original and processed frames |

I also introduced dedicated Python tools called **Check Video Frames** and **Compare Enhanced Frames**.

These allow me to extract corresponding frames from original and enhanced videos, compare their colors and detail, and use local vision models to help identify potential problems.

![Three crops of Tears of Steel comparing bicubic upscaling, Media Enhancement and the original 4K footage](images/upscaling-720p-to-4k.png)

*An actual comparison between conventional upscaling, Media Enhancement and the original 4K footage.*

I still watch the resulting videos myself. A single frame can look perfectly fine while a moving hand, a face or an object passing through the background reveals a problem that only becomes apparent during playback.

## Challenges and Breakthroughs

One of my earliest tests on the RTX 5060 illustrates just how complicated this project became.

On August 9, I processed a 41-second video containing 985 original frames and successfully generated 4,925 frames at 120 fps.

The output passed the visual checks. There were no malformed frames, driver errors or crashes.

There was just one problem.

I couldn't achieve the same result reliably in real time while watching the video in MPC-HC.

Generating frames offline and delivering them quickly enough to maintain uninterrupted playback turned out to be two very different engineering challenges.

Later in development, I encountered what became the biggest roadblock in the project. I spent far too long running variations of the same tests without making meaningful progress.

Eventually, I took the problem to Claude, which approached it differently and implemented direct GPU output using Direct3D 11.

This allowed video frames to remain on the graphics card through processing and rendering, eliminating unnecessary transfers through system memory.

It was one of the most significant breakthroughs in the development of Media Enhancement. It also taught me something about working with AI that I've carried forward ever since.

Sometimes the solution requires stepping back and questioning the entire approach.

### Opening the project to others

Publishing on GitHub introduced another important part of development.

People started testing Media Enhancement on hardware configurations, media players, displays and video files that I didn't have access to myself.

One example was a user who reported that seeking through a video could cause playback to freeze when direct GPU output was enabled.

After implementing a fix, I managed to complete 30 consecutive seeks without a single freeze. The person who originally reported the problem later confirmed that it was resolved on their system as well.

[Read the original issue and resolution](https://github.com/FHD81/media-enhancement/issues/12)

Feedback like that has become invaluable.

## What's Next

I've recently started creating demonstration videos, screenshots and side-by-side comparisons for GitHub and YouTube to help people understand what Media Enhancement actually does.

It turns out that demonstrating the difference between 24 fps and 120 fps on a platform that plays video at 60 fps presents a challenge of its own.

That's one of the reasons I started creating slow-motion comparisons and separate high-frame-rate demonstrations.

**Watch the demonstrations**

- [Media Enhancement — 4K demonstration](https://youtu.be/lxDA9dlAr_A)
- [Anime enhancement — 4K demonstration](https://youtu.be/pabxVnIvfc8)

There are still plenty of things I'd like to improve, particularly motion accuracy, picture quality, hardware compatibility, performance and the restoration of older recordings.

I also want to continue exploring what can be achieved with locally running AI models and consumer graphics cards.

Media Enhancement remains an independent project that I develop because I genuinely enjoy using it. I make it available free of charge, and I appreciate everyone who takes the time to try it, report a problem or suggest something I hadn't considered.

When I started this project, all I wanted was to watch a movie at 120 fps on my TV.

Today, I'm just as interested in what someone might have sitting on an old videotape in a drawer.

**— Fahad | FHD81**

*Footage and comparison images from [Tears of Steel](https://mango.blender.org/), © Blender Foundation, licensed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).*
