This tutorial has moved here:

https://github.com/LMMS/lmms/wiki/Compiling-lmms-(On-Windows)

# Compile LMMS on Windows
## WARNING:  This is a WIP

###Using msys2

 1. Download and install `msys2` from https://msys2.github.io/

 1. Launch MSYS2 shell, update:

   ```bash
   pacman -Syu
   ```

 1. Install the 64-bit toolchain

   ```bash
   pacman -S mingw-w64-x86_64-gcc
   ```
   > **Note:**  For The 32-bit toolchain, rerun the above command, replacing `x86_64` with `i686`
 1. Install dependencies

   ```bash
   pacman -S git pkgconfig make wget p7zip gzip tar binutils mingw-w64-x86_64-qt4
   ```

 1. Download `fetch_ppa.sh` helper script

   ```bash
   wget https://gist.githubusercontent.com/Umcaruje/1966a7a747fb393c41e6/raw/de80e4010b7d66525604a4da48750ea10af37ee2/fetch_ppa.sh --no-check-certificate
   ```

 1. Download `extract_debs.sh` helper script

   ```bash
   wget https://gist.githubusercontent.com/Umcaruje/1966a7a747fb393c41e6/raw/46c88c892c3db8d1f7b0491def3d2d6413818be6/extract_debs.sh --no-check-certificate
   ```

 1. Download deb packages (takes about 10 minutes on a good connection)

   ```bash
   ./fetch_ppa.sh
   ```

 1. Extract DLLs from deb packages

   ```bash
   ./extract_debs.sh
   ```

 1. Change permissions of `qconfig.h` to allow overwrite:
   ```bash
   chmod u+w /mingw64/include/qt4/Qt/qconfig.h
   chmod u+w /mingw64/include/qt4/QtCore/qconfig.h
   ```
 1. Copy the `mingw32` and `mingw64` directories to `/` (to match msys2 environment)

   ```bash
   # \cp = clobber existing files, mandatory!
   \cp -r ppa/opt/mingw* /
   ```

 1. Ignore `~/ppa/usr` (only contains command documentation)

 1. Configure git to ignore bad certs (necessary evil unless you want to setup CA certs)

   ```bash
   mkdir .git; touch .git/config
   git config --global http.sslverify false
   ```
 
 1. Clone the code repository

  ```bash
  git clone -b master https://github.com/lmms/lmms.git
  ``` 

 1. Patch Win64 toolchain file `cmake/modules/Win64Toolchain.cmake`
  ```cmake
  SET(MINGW_PREFIX /mingw64)
  SET(MINGW_PREFIX32 /mingw32)
  ```

 1. Patch MinGW toolchain file `cmake/modules/MinGWCrossCompile.cmake`
 
  ```cmake
  # line :10, comment out:
  # SET(MINGW_TOOL_PREFIX ...

  # line :28, comment out:
  # SET(PKG_CONFIG_EXECUTABLE ...

  # line :31, comment out:
  # SET(QT_QMAKE_EXECUTABLE ...
  ```

 1. Disable using C/C++ response files `CMakeLists.txt`

  ```cmake
  # line :6
  SET(CMAKE_C_USE_RESPONSE_FILE_FOR_INCLUDES OFF)
  SET(CMAKE_C_USE_RESPONSE_FILE_FOR_OBJECTS OFF)
  SET(CMAKE_CXX_USE_RESPONSE_FILE_FOR_INCLUDES OFF)
  SET(CMAKE_CXX_RESPONSE_FILE_FOR_OBJECTS OFF)
  ```

 1. Create symbolic links for CMD-style paths (workaround msys2's [`moc.exe`](https://gist.github.com/tresf/de0aad39c36e076e61a1) issue)

   * Open CMD as administrator (Start, "CMD", `CTRL + SHIFT + ENTER`)
   * Run the following commands:

      ```cmd
      mklink /d C:\mingw64 c:\msys64\mingw64
      mklink /d C:\home c:\msys64\home
      ```
 1. Build `fluid.exe` from source

   ```bash
   wget http://fltk.org/pub/fltk/1.3.3/fltk-1.3.3-source.tar.gz
   tar zxf fltk-1.3.3-source.tar.gz
   rm fltk-1.3.3-source.tar.gz
   cd fltk-1.3.3
   ./configure
   make
   make install
   cd ~/lmms
   ```


 1. Change path to fluid executable in `plugins/zynaddsubfx/CMakeLists.txt`

   ```cmake
   IF(MINGW_PREFIX)
        SET(FLTK_FLUID_EXECUTABLE "/usr/local/bin/fluid")
                        HERE -----^
   ENDIF()
   ```
 1. Enable `-fpermissive` in Zyn's make file `plugins/zynaddsubfx/CMakeLists.txt`

  ```cmake
  # line :20
  SET(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O2 -Wno-write-strings -Wno-deprecated-declarations -fpermissive")
                                                                             HERE ------------^
  ```

 1. Run configure

  ```bash
  cd ~/lmms
  mkdir build target
  cd build
  ../build_mingw64
  ```

 1. Build

  ```bash
  make --VERBOSE=1
  ```

--- 

###DO NOT USE - OLD STEPS

 1. Download [CMake for Windows](http://www.cmake.org/download/)
  * When prompted, add CMake to your System PATH
 1. Download [Mingw for Windows](http://www.mingw.org/download/installer?) (online installer)
  * Launch **MinGW Installation Manager**, select the following packages:

    ```
    mingw-developer-toolkit
    mingw32-base
    mingw32-gcc-g++
    msys-base
    ```
  * And under "All Packages"

    ```
     mingw32-pthreads-w32
    ```
 1. Install pkg-config:
  * Download [`pkgconfig`] (http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/pkg-config_0.23-3_win32.zip) (gnome.org)
  * Extract `pkg-config.exe` to `C:\MinGW\bin`
  * Download [`glib`](http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib_2.28.1-1_win32.zip) (gnome.org)
  * Extract `libglib-2.0-0.dll` to `C:\MinGW\bin`
  * Copy `C:\MinGW\bin\libintl-8.dll` to `C:\MinGW\bin\intl.dll`
 1. Download [`wget`](http://sourceforge.net/project/downloading.php?groupname=mingw&filename=wget-1.9.1-mingwPORT.tar.bz2&use_mirror=softlayer) (sourceforge.net)
  * Using [7zip](http://www.7-zip.org/download.html) (7-zip.org), extract wget.exe to `C:\MinGW\msys\1.0\bin`
 1. Download [`gzip`](http://www.gzip.org/gzip124xN.zip)
  * Extract `gzip.exe` to `C:\MinGW\bin`
 1. Add `C:\MinGW\bin` to your system PATH (adds `ar.exe` utility)
 1. Download [`Qt 4.8.6`](http://ftp.fau.de/qtproject/archive/qt/4.8/4.8.6/qt-opensource-windows-x86-mingw482-4.8.6-1.exe)
  * Install it in its defualt folder
 1. Add `C:\Qt\4.8.6\bin` to your system PATH
 1. Download [`Umcaruje/fetch_ppa.sh`](https://gist.githubusercontent.com/Umcaruje/1966a7a747fb393c41e6/raw/dea86c2678bb524f495a0ecd68a1ad7864060f5a/fetch_ppa.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 1. Download [`Umcaruje/extract_debs.sh`](https://gist.githubusercontent.com/Umcaruje/1966a7a747fb393c41e6/raw/46c88c892c3db8d1f7b0491def3d2d6413818be6/extract_debs.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 1. Launch msys using `C:\MinGW\msys\1.0\msys.bat`
 1. Get all Deb packages:

  ```bash
  ./fetch_ppa.sh
  ```
 1. Extract all deb packages:

  ```bash
  ./extract_debs.sh
  ```

  (WARNING, BELOW NOT TESTED)
 1. Move all folders from `C:\MinGW\msys\1.0\home\%USERNAME%\ppa\opt\mingw32` to `C:\MinGW\mingw32\`

 1. Download and extract [lmms source](https://github.com/LMMS/lmms/archive/master.zip) to `%USERPROFILE%\lmms`

 1. Open the Command Prompt (cmd)

 1. Change the pkg-config path, so it founds our libs:
 
 ```batch
 set PKG_CONFIG_PATH=C:\MinGW\mingw32\lib\pkgconfig;
 ```

 1. Start build with MinGW environment:

 ```batch
 cd lmms
 mkdir build target
 cd build
 # Remove CMakeCache.txt if this isn't the first time you run CMake
 del CMakeCache.txt
 cmake -G "MinGW Makefiles" .. -DCMAKE_INSTALL_PREFIX=../target/
 ```

 1. Run make
 ```batch
 make
 ```

 FIXME - https://gist.github.com/Umcaruje/3c2038dfba8bd762344e PThreads error.