Licences of ffmpeg.exe and ffprobe.exe (our FFmpeg: the same build in the app's convert
folder and in the download helper's ffmpeg folder)

The programs are FFmpeg 8.1.2 under the GNU General Public License, version 2 or
later (LICENSE.txt, one folder up). The complete source code they were built from, with
the build script, is in Convert-FFmpeg-source.zip.

What is built into them, and the licence of each part:
  FFmpeg 8.1.2                FFmpeg-LICENSE.md, FFmpeg-COPYING.GPLv2.txt (GPL v2 or later)
  x264 (stable, b35605ac)       x264-COPYING.txt (GPL v2 or later)
  x265 4.3                       x265-COPYING.txt (GPL v2 or later)
  nv-codec-headers 11.0.10.3     nv-codec-headers-LICENSE.txt (MIT)
  AMF headers 1.4.36              AMF-LICENSE.txt (MIT)
  libvpl 2.17.0                   libvpl-LICENSE.txt (MIT)
  MinGW-w64 runtime               mingw-w64-runtime-COPYING.txt
  winpthreads                     winpthreads-COPYING.txt (MIT and BSD)
  GCC runtime (libgcc, libstdc++) GCC-RUNTIME-LIBRARY-EXCEPTION.txt: GPL v3 with the GCC
                                  Runtime Library Exception, which allows them in a program
                                  under any licence

Windows' own Media Foundation (for Windows' H.264 encoder) and Direct3D 11 are parts of
Windows, loaded from Windows when they are used.
