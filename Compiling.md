
## Dependencies

The following packages are required for building.  Since most desktops offer these libraries through package repositories, we recommend using the [Dependency Quickstart](#dependencies-quickstart) for most purposes.

If a package is not available for your platform, you may need to manually install.

### Build Toolchain
| Supported | Toolchain | Version | Notes | 
|-----------|-----------|---------|-------| 
| ✔️ | [`cmake`](https://cmake.org/) | `2.8.11` | Required for [Qt5](compile#qt5)|
| ✔️ | [`cmake`](https://cmake.org/) | [`2.8.9`](../blob/master/CMakeLists.txt#L1) |  [`lmms>=master`](../tree/master) |
| ✔️ | [`cmake`](https://cmake.org/) | [`2.8.7`](../blob/stable-1.2/CMakeLists.txt#L1) | [`lmms<=stable-1.2`](../tree/stable-1.2) |
| ✔️ | [`cmake`](https://cmake.org/) | [`2.4.5`](../blob/stable-1.1/CMakeLists.txt#L1) | [`lmms<=stable-1.1`](../tree/stable-1.1) |

### Compiler
| Supported | Compiler | Version |
|-----------|----------|---------|
| ✔️ | [`gcc/g++`](http://gcc.gnu.org/) | `c++11` |
| ✔️ | [`clang`](http://gcc.gnu.org/) |  |
| ✔️ | [`mingw-w64`](https://sourceforge.net/projects/mingw-w64/) |  | 
| ❌  | [`msvc++`](https://visualstudio.com/vs/cplusplus/) | Not yet supported |

### Libraries

| Required | Library | Version | Description | 
|----------|---------|---------|-------------|
| ✔️ | [`Qt5`](http://qt.io) | `>=5.0.0` | Recommended over Qt4, see [Using Qt5](#using-qt5) below. |
| ✔️ | [`Qt4`](http://qt.io) | `>=4.3.0` | Optional instead of Qt5, `>=4.4.x` recommended | 
| ✔️ | [`libsndfile`](http://www.mega-nerd.com/libsndfile/) |  | Reading and writing sound files |
| ✔️ | [`fftw3`](http://www.fftw.org/) | | Fast fourier transform computing library |
|   | [`libvorbis`](http://xiph.org/vorbis/) | | Audio encoding library |
|   | [`libsamplerate`](http://www.mega-nerd.com/SRC/) | `>=0.1.7` | Audio sample rate converter |
|   | [`libogg`](http://xiph.org/ogg/) | | Multimedia container format |
|   | [`wine`](http://www.winehq.org/) | | Windows-on-Unix (needed for VST support) |
|   | [`libstk`](http://ccrma.stanford.edu/software/stk/) | | Signal processing and algorithmic synthesis library |
|   | [`libfluidsynth`](http://fluidsynth.sourceforge.net/) | | SoundFont synthesis library |
|   | [`fltk`](http://www.fltk.org/) |  | Lightweight GUI library (needed by ZynAddSubFX) |
|   | [`jack`](http://jackaudio.org/)|  | Software and hardware audio routing |
|   | [`sdl`](http://www.libsdl.org/)|  | Audio interface library* |
|   | [`alsa`](http://www.alsa-project.org/) |  | Audio interface library* |
|   | [`libportaudio`](http://www.portaudio.com/)|  | Audio interface library* | 
|   | [`libsoundio`](http://libsound.io/)|  | Audio interface library* |

   > \*One one or more required for audio playback

### Dependencies Quickstart
Each platform requires a [compiler](#compiler) and several [libraries](#libraries).  We've selected the most common settings for you.

| Ubuntu | Debian | Fedora | openSUSE | Arch | macOS | Windows |
|--------|--------|--------|----------|------|-------|---------|
| [Qt5](dependencies-ubuntu#qt5), [Qt4](dependencies-ubuntu#qt4) | [Qt4](dependencies-debian#qt4) | [Missing](dependencies-fedora) | [Qt5](dependencies-opensuse#qt5), [Qt4](dependencies-opensuse#qt4) | [Qt5](dependencies-arch) | [Qt5](dependencies-macos#qt5), [Qt4](dependencies#qt4-macos) | [crosscompile](dependencies-windows#ubuntu-cross-compile), [Qt4](dependencies-windows#windows-os) |

&nbsp;&nbsp;&nbsp; ... platform missing?  Add it [here](Dependencies-FooBar).
<br><!-- End Section --><br>



## Clone Source Code
Before preparing the build environment, you must have a copy of the source code*.
```bash
# clone the "master" branch (e.g. "stable-1.2", etc)
git clone -b master https://github.com/lmms/lmms
```
   > \* Advanced users may prefer to download a tarball instead.  You may do so here:
[zip](https://github.com/LMMS/lmms/archive/master.tar.gz) | [tarball](https://github.com/LMMS/lmms/archive/master.tar.gz)<br>
   > \* For all available [branch names e.g. `master`, `stable-1.2` click here](../branches)

For most users, this will create a folder `~/lmms` which can be used for building.  If you're already using `~/lmms` for samples you'll see `path 'lmms' already exists`, use an alternate location e.g. `~/Desktop` and try again.

<br><!-- End Section --><br>



## Build Environment
The [`cmake` toolchain](#build-toolchain) offers several [built-in configuration options](https://cmake.org/cmake/help/v3.0/manual/cmake-variables.7.html).  In addition, LMMS adds several options useful for building.  Below are a list of the most standard options.  We recommend using the [CMake Quickstart](#cmake-quickstart) for most purposes.

### Build Options
| Option* | Description | Common Values |
|--------|-------------|-------|
| [`CMAKE_INSTALL_PREFIX`](https://cmake.org/cmake/help/v3.0/variable/CMAKE_INSTALL_PREFIX.html) | Install to non-standard (non-root) location.  This is generally preferred, especially for coding, testing and packaging. | `../install` |
| [`CMAKE_BUILD_TYPE`](https://cmake.org/cmake/help/v3.0/variable/CMAKE_BUILD_TYPE.html) | Force build to include debugging or optimization symbols | `Release`, `Debug`, `RelWithDebInfo` |
| [`FORCE_VERSION`](../blob/master/cmake/modules/VersionInfo.cmake) | Force version within software, useful for distributing one-off packages | `internal`, `1.2.3-myfix` |
| [`PLUGIN_LIST`](../blob/master/plugins/CMakeLists.txt) | Limit build only to the specified [`/plugins/`](../blob/master/plugins/), used to reduce compile time, such as when [bisecting](https://git-scm.com/docs/git-bisect) | `"audio_file_processor kicker triple_oscillator"` |
| [`WANT_SDL`, `WANT_SWH`, `WANT_VST`...](../blob/master/CMakeLists.txt) | Toggle on/off a library, dependency or feature | `ON`, `OFF` |

> \* When provided on command line, all [options](#build-options) must be prefixed with `-D`, e.g<br>
> `cmake -DCMAKE_BUILD_TYPE=Debug`

&nbsp;&nbsp;&nbsp; ... still need help?  Ask on our [Discord chat server](https://discord.gg/5kSc32Z)

### CMake Quickstart
Assumes you've already [installed dependencies](#dependencies-quickstart) and [cloned the source code](#clone-source-code)
1. Prepare `build` and, optionally, the `target` directories
   ```bash
   cd lmms
   mkdir build target
   cd build
   ```

2. And then choose one of the following...
   #### Building for [Windows](dependencies-windows)*
   ```bash
   # from "build" directory
   ../cmake/build_mingw64.sh
   ```
   > \* For 32-bit,  use `build_mingw32.sh` instead

   -- OR --

   #### All other platforms
   ```bash
   # from "build" directory
   cmake .. -DCMAKE_INSTALL_PREFIX=../target/
   ```

<br><!-- End Section --><br>



## Compilation
1. !!Fetch code
1. !!Minimalist plugins compile
1. !!Complile with debug flags
1. !!Full plugins compile

<br><!-- End Section --><br>



## Debugging
!!Debugging steps here
