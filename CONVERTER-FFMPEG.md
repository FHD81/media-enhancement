# FFmpeg in Media Enhancement Converter for Windows

The x64 Converter package version 1.0.1.0 uses the shared Windows build of FFmpeg n9.1-36-g6a99270c64 dated 15 December 2026. FFmpeg is copyright the FFmpeg developers. Converter uses the following libraries under the [GNU Lesser General Public License, version 3](https://github.com/FFmpeg/FFmpeg/blob/6a99270c64693cc15df80e2fc8ce6b1628a954b5/COPYING.LGPLv3), together with the incorporated terms of the [GNU General Public License, version 3](https://github.com/FFmpeg/FFmpeg/blob/6a99270c64693cc15df80e2fc8ce6b1628a954b5/COPYING.GPLv3).

- `avcodec-63.dll`
- `avfilter-12.dll`
- `avformat-63.dll`
- `avutil-61.dll`
- `swresample-7.dll`
- `swscale-10.dll`

FHD81 ships these six DLLs unchanged from the upstream LGPL shared build. The package includes both license texts in `Converter\THIRD-PARTY-NOTICES.txt`. Components used by the build retain their own notices and license terms.

## Get the source and build instructions

These downloads are available without charge. Use the pinned revisions below to identify the supplied build. A current branch or a file labelled “latest” can change.

| Material | Revision | Download |
| --- | --- | --- |
| [FFmpeg source](https://github.com/FFmpeg/FFmpeg/tree/6a99270c64693cc15df80e2fc8ce6b1628a954b5) | `6a99270c64693cc15df80e2fc8ce6b1628a954b5` | [Source archive](https://codeload.github.com/FFmpeg/FFmpeg/tar.gz/6a99270c64693cc15df80e2fc8ce6b1628a954b5) |
| [FFmpeg-Builds scripts and patches](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/0b392d468c422feddf541738819e53fcc5a857c4) | `0b392d468c422feddf541738819e53fcc5a857c4` | [Build archive](https://codeload.github.com/FFmpeg-Builds/FFmpeg-Builds/tar.gz/0b392d468c422feddf541738819e53fcc5a857c4) |

The build corresponds to the [15 December upstream build](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-15-12-47). Select the Windows x64 LGPL shared 9.1 variant. The [build script](https://github.com/FFmpeg-Builds/FFmpeg-Builds/blob/0b392d468c422feddf541738819e53fcc5a857c4/build.sh) takes the target `win64`, variant `lgpl-shared` and add-in `9.1`. Use the FFmpeg revision in the table for the source checkout because the 9.1 release branch advances.

For the libraries used by that build, open the [dependency recipes](https://github.com/FFmpeg-Builds/FFmpeg-Builds/tree/0b392d468c422feddf541738819e53fcc5a857c4/scripts.d). The same files are in `scripts.d` in the build archive. Each applicable recipe identifies where to get its source and which revision to use, usually as `SCRIPT_REPO` and `SCRIPT_COMMIT`. Check the recipe’s target and variant conditions. The archive also contains recipes for other platforms and editions. The FFmpeg source archive alone does not include third-party library sources.

## Replacing the libraries

Converter links to separate DLLs at runtime. You may use modified, interface-compatible versions of the FFmpeg libraries and reverse engineer the combined work for debugging those modifications. No Converter license term limits rights granted by the applicable open-source licenses.

For local testing, use a writable working copy of the application files you are entitled to use. Keep the directory layout and place the compatible x64 DLLs alongside `MediaEnhancementConvert.exe` in the working copy. Use the same DLL filenames and compatible interfaces. Leave the protected Store installation and Windows permissions unchanged. Microsoft Store updates manage the installed copy.

## Configuration

The following configuration was recorded from the supplied FFmpeg build.

```text
--prefix=/ffbuild/prefix --pkg-config-flags=--static --pkg-config=pkg-config --cross-prefix=x86_64-w64-mingw32- --arch=x86_64 --target-os=mingw32 --enable-version3 --disable-debug --enable-shared --disable-static --disable-w32threads --enable-pthreads --enable-iconv --enable-zlib --enable-libxml2 --enable-libvmaf --enable-fontconfig --enable-libharfbuzz --enable-libfreetype --enable-libfribidi --enable-lcms2 --enable-vulkan --enable-libdav1d --enable-libvorbis --enable-librav1e --enable-librsvg --disable-libxcb --disable-xlib --disable-libpulse --enable-gmp --enable-lzma --enable-liblcevc-dec --enable-opencl --enable-amf --enable-libaom --disable-avisynth --enable-chromaprint --disable-libdavs2 --disable-libdvdread --disable-libdvdnav --disable-libfdk-aac --enable-ffnvcodec --enable-cuda-llvm --disable-frei0r --enable-libgme --enable-libkvazaar --enable-libaribb24 --enable-libaribcaption --enable-libass --enable-libbluray --enable-libcurl --enable-libjxl --enable-libmp3lame --enable-libopus --enable-libplacebo --enable-librist --enable-libssh --enable-libtheora --enable-libvpx --enable-libwebp --enable-libzmq --enable-lv2 --enable-libvpl --enable-openal --enable-liboapv --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopenh264 --enable-libopenjpeg --enable-libopenmpt --disable-librubberband --enable-schannel --enable-sdl2 --enable-libsnappy --enable-libsoxr --enable-libsrt --enable-libsvtav1 --enable-libtwolame --enable-libuavs3d --disable-libdrm --enable-vaapi --enable-vapoursynth --disable-libvidstab --enable-libvvenc --disable-whisper --disable-libx264 --disable-libx265 --disable-libxavs2 --disable-libxvid --enable-libzimg --disable-libzvbi --extra-cflags=-DLIBTWOLAME_STATIC --extra-cxxflags= --extra-libs=-lgomp --extra-ldflags=-pthread --extra-ldexeflags= --cc=x86_64-w64-mingw32-gcc --cxx=x86_64-w64-mingw32-g++ --ar=x86_64-w64-mingw32-gcc-ar --ranlib=x86_64-w64-mingw32-gcc-ranlib --nm=x86_64-w64-mingw32-gcc-nm --extra-version=20261215
```

If a source link stops working or you need help locating a component, email [fhd81live@gmail.com](mailto:fhd81live@gmail.com) with the Converter version and component name.
