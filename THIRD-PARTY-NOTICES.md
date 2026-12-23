# Third-party notices

The Media Enhancement installer contains or installs the software below, and the browser extension contains the code listed at the end. Each component keeps its own licence.

## NVIDIA Video Effects SDK runtime 1.3.1

- **What:** runtime libraries and models of the NVIDIA Video Effects SDK 1.3.1, used for Video Super Resolution and Video Frame Generation in the player and the converter.
- **Licence:** the NVIDIA Software License Agreement, the Product-Specific Terms for NVIDIA AI Products and the NVIDIA Open Model License Agreement. Setup installs these documents with the runtime, in the `VideoFX\license` folder of the installation.
- **Models:** Licensed by NVIDIA Corporation under the NVIDIA Open Model License.
- **The runtime's own third-party licences:** in `VideoFX\bin\ThirdPartyLicenses.txt`, which Setup installs with the runtime.
- The runtime libraries are distributed as part of Media Enhancement, for use with it only.
- Copyright © NVIDIA Corporation. All rights reserved.

## MPC-HC 2.8.7

- **What:** the unmodified MPC-HC installer. From version 1.5.0 Setup does not carry it: it downloads it from the MPC-HC project's 2.8.7 release, checks its SHA-256, and runs it only when MPC-HC is missing, or when you choose to update it.
- **Licence:** GNU General Public License, version 3. The licence text is installed with MPC-HC.
- **Source code:** <https://github.com/clsid2/mpc-hc>. This build is published in the release tagged 2.8.7: <https://github.com/clsid2/mpc-hc/releases/tag/2.8.7>.
- **Relationship:** Media Enhancement contains no MPC-HC code. MPC-HC loads it as an external DirectShow filter.

## MPC Video Renderer 0.11.2 (modified)

- **What:** a modified copy of MPC Video Renderer, revision 2638 (commit `ca9ca65`), from version 1.8.14. On PCs with a display of 200 Hz or more, Setup puts it in the `MPCVR` folder of MPC-HC and keeps the original beside it as `MpcVideoRenderer64.original.ax`.
- **Changes (22 December 2026):** for SDR video of about 240 pictures a second on a display of at least that rate, a longer frame queue and two faster drawing steps. The list of changed files is at the top of `history.txt` in the source.
- **Licence:** GNU General Public License, version 3. Setup installs the text beside the renderer. The Adaptive sharpen shader inside keeps its own licence (Copyright (c) 2015, bacondither), which is in `Source/HighRefreshShaders.h`.
- **Source code:** attached to each release that contains it, as *MPC Video Renderer modified source*.
- **Original:** <https://github.com/Aleksoid1978/VideoRenderer> by Aleksoid1978 and v0lt. It includes [MinHook](https://github.com/TsudaKageyu/minhook) (BSD 2-Clause).
- **Relationship:** a separate program file that MPC-HC and, with the profile, PotPlayer load. Media Enhancement contains none of its code.

## Optional players

**VLC.** Player Setup includes the Media Enhancement video filter plug-in. VLC itself is obtained separately from [VideoLAN](https://www.videolan.org/vlc/). The plug-in uses the [VLC 3 plug-in API](https://github.com/videolan/vlc/blob/3.0.x/include/vlc_plugin.h) under the [GNU LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). [VLC 3.0.24 source](https://download.videolan.org/pub/videolan/vlc/3.0.24/).

**PotPlayer.** The profile tool configures a separate installation. [Kakao distributes PotPlayer](https://potplayer.tv/) under its [own terms](https://potplayer.tv/publicRelation). No PotPlayer binary is included.

## Converter and FFmpeg

The converter uses dynamically linked FFmpeg 9.1 libraries from the Windows x64 LGPL shared build (`n9.1-36-g6a99270c64`). Copyright belongs to the FFmpeg developers and the respective contributors. The libraries are provided under the [GNU LGPL v3](https://www.gnu.org/licenses/lgpl-3.0.html), incorporating the [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html). You may replace these libraries with compatible modified versions and reverse engineer the combined work to debug those modifications. The licence on Media Enhancement does not restrict these rights.

- [Corresponding FFmpeg source archive](https://github.com/FFmpeg/FFmpeg/archive/6a99270c64693cc15df80e2fc8ce6b1628a954b5.tar.gz) · [source tree](https://github.com/FFmpeg/FFmpeg/tree/6a99270c64693cc15df80e2fc8ce6b1628a954b5)
- [Build scripts and dependency recipes](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/0b392d468c422feddf541738819e53fcc5a857c4) · [upstream build](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-15-12-47)

## NVIDIA Optical Flow API

Converter stabilization uses the [NVIDIA Optical Flow API 2.0 header](https://github.com/NVIDIA/NVIDIAOpticalFlowSDK/blob/edb50da3cf849840d680249aa6dbef248ebce2ca/nvOpticalFlowCommon.h). The display driver supplies the implementation.

```text
Copyright(c) 2020, NVIDIA CORPORATION. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided
that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the
   following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and
   the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or
   promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED
WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A
PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY
DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO,
PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION)
HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING
NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

## Microsoft Visual C++ Redistributable (x64)

- **What:** the unmodified Microsoft Visual C++ runtime installer, version 14.40 or newer. The NVIDIA runtime files need it. From version 1.5.0 Setup does not carry it: it downloads it from Microsoft, checks Microsoft's signature, and runs it only when the runtime is missing or older.
- **Licence:** Microsoft's licence terms for the Visual C++ runtime. Its installer shows them when it runs on its own, but Setup runs it silently. Microsoft's download page: <https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist>.

## Microsoft DirectShow base classes

- **What:** the DirectShow base classes from Microsoft's Windows classic samples, compiled unmodified into the Media Enhancement filter (`MediaEnhancement.ax`):
  - Repository: <https://github.com/microsoft/Windows-classic-samples>
  - Folder: `Samples/Win7Samples/multimedia/directshow/baseclasses`
  - Commit: `434f6002bdf9cf9829406c3ff2b33387982d6168`
- **Licence:** MIT, reproduced here:

```
The MIT License (MIT)

Copyright (c) Microsoft Corporation

Permission is hereby granted, free of charge, to any person obtaining a copy
 of this software and associated documentation files (the "Software"), to deal
 in the Software without restriction, including without limitation the rights
 to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
 copies of the Software, and to permit persons to whom the Software is
 furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
 all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
 OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
 THE SOFTWARE.
```

## Method credit

Media Enhancement's sharpening pass follows the contrast-adaptive sharpening method that AMD published as FidelityFX CAS. The implementation is Media Enhancement's own.

## Browser extension: AMD FidelityFX Super Resolution 1 (RCAS)

- **What:** the extension's sharpening pass is a port of RCAS from AMD's `ffx_fsr1.h`.
- **Licence:** MIT, reproduced here:

```
Copyright (c) 2021 Advanced Micro Devices, Inc. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## Browser extension: Catmull-Rom sampling in nine taps (Matt Pettineo)

- **What:** the extension's enlargement samples with Catmull-Rom weights from nine bilinear taps; the function is a port of `SampleTextureCatmullRom` by Matt Pettineo (MJP): <https://gist.github.com/TheRealMJP/c83b8c0f46b63f3a88a5986f4fa982b1>.
- **Licence:** MIT, the licence of all of the author's public gists (<https://gist.github.com/TheRealMJP/bc503b0b87b643d3505d41eab8b332ae>), reproduced here:

```
Copyright (c) 2019 MJP

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

## OpenCV DIS optical flow

The player and converter also use a CUDA adaptation of the extension’s motion estimator.

- **What:** the extension's motion estimation follows the Dense Inverse Search optical flow method (T. Kroeger, R. Timofte, D. Dai and L. Van Gool, "Fast Optical Flow using Dense Inverse Search", ECCV 2016) as OpenCV implements it (`modules/video/src/dis_flow.cpp` and `modules/video/src/opencl/dis_flow.cl`). It was written anew in WGSL and differs from the original: both flow directions in one pass, no variational refinement, flow at half resolution.
- **Copyright,** as listed in OpenCV's `COPYRIGHT` file (reproduced in `THIRD-PARTY-NOTICES.txt` inside each extension package): Intel Corporation (2000-2022); Willow Garage Inc. (2009-2011); NVIDIA Corporation (2009-2016); Advanced Micro Devices, Inc. (2010-2013); OpenCV Foundation (2015-2023); Itseez Inc. (2008-2016); Xperience AI (2019-2023); Shenzhen Institute of Artificial Intelligence and Robotics for Society (2019-2022); Southern University of Science And Technology (2022-2023); OpenCV AI (2023-2025); Bigvision LLC (2024). Third-party copyrights are property of their respective owners.
- **Licence:** OpenCV is licensed under the Apache License, Version 2.0: <https://www.apache.org/licenses/LICENSE-2.0>. The full text is in `THIRD-PARTY-NOTICES.txt` inside each extension package.
- **`dis_flow.cpp` licence header:** that file carries OpenCV's earlier 3-clause BSD licence header (Copyright (C) 2000-2008, Intel Corporation; Copyright (C) 2009, Willow Garage Inc.; third-party copyrights are property of their respective owners). The header is reproduced in full in `THIRD-PARTY-NOTICES.txt` inside each extension package.
- **Source code:** <https://github.com/opencv/opencv>.

## Ultra motion: RIFE 4.26 and 4.25 (Practical-RIFE)

- **Player and converter:** from Media Enhancement 1.9 and Converter 0.8.0, Ultra motion runs the network of RIFE 4.26 from Practical-RIFE, written anew for CUDA. Its trained weights, rounded to half precision, are inside `MediaEnhancement.ax`, `libmediaenhancement_plugin.dll` and `MediaEnhancementConvert.exe`.
- **Browser extension:** from 1.5.5 the extension's learned motion (Ultra motion from 1.7.0) runs the network of RIFE 4.25 from Practical-RIFE (after Zhewei Huang, Tianyuan Zhang, Wen Heng, Boxin Shi and Shuchang Zhou, "Real-Time Intermediate Flow Estimation for Video Frame Interpolation", ECCV 2022), written anew in WGSL (`engine/learned.js`); `engine/rife425.bin` holds its trained weights, rounded to half precision.
- **Licence:** MIT, reproduced here and in the `THIRD-PARTY-NOTICES.txt` that comes with each program and extension package:

```
MIT License

Copyright (c) 2021 hzwer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

- **Source code:** <https://github.com/hzwer/Practical-RIFE>.

## Pictures and video in the README

*Sol Levante* by Netflix and Production I.G, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); *Sintel*, © Blender Foundation | durian.blender.org, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); *A Trip Down Market Street* (1906), public domain; StEM2 -- Copyright 2022 -- American Society of Cinematographers -- All rights reserved. I cropped, enlarged and slowed down the clips and added frames.
