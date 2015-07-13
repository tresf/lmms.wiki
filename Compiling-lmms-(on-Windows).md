# Compile LMMS on Windows
## WARNING:  This is a WIP and not currently working!
 1. Download [CMake for Windows](http://www.cmake.org/download/)
  * When prompted, add CMake to your System PATH
 2. Download [Mingw for Windows](http://www.mingw.org/download/installer?) (online installer)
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
 2. Install pkg-config:
  * Download [`pkgconfig`] (http://ftp.gnome.org/pub/gnome/binaries/win32/dependencies/pkg-config_0.23-3_win32.zip) (gnome.org)
  * Extract `pkg-config.exe` to `C:\MinGW\bin`
  * Download [`glib`](http://ftp.gnome.org/pub/gnome/binaries/win32/glib/2.28/glib_2.28.1-1_win32.zip) (gnome.org)
  * Extract `libglib-2.0-0.dll` to `C:\MinGW\bin`
  * Copy `C:\MinGW\bin\libintl-8.dll` to `C:\MinGW\bin\intl.dll`
 3. Download [`wget.exe`](http://sourceforge.net/project/downloading.php?groupname=mingw&filename=wget-1.9.1-mingwPORT.tar.bz2&use_mirror=softlayer) (sourceforge.net)
  * Using [7zip](http://www.7-zip.org/download.html) (7-zip.org), extract wget.exe to `C:\MinGW\msys\1.0\bin`
 4. Add `C:\MinGW\bin` to your system PATH (adds `ar.exe` utility)
 5. Download [`tresf/fetch_ppa.sh`](https://gist.githubusercontent.com/tresf/445828d7da04d2cc8d26/raw/63494adf7ebbf48ec3a1cf6b76b5536af64c74cd/fetch_ppa.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 6. Download [`tresf/extract_debs.sh`](https://gist.githubusercontent.com/tresf/445828d7da04d2cc8d26/raw/46c88c892c3db8d1f7b0491def3d2d6413818be6/extract_debs.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 7. Launch msys using `C:\MinGW\msys\1.0\msys.bat`
 8. Get all Deb packages:

  ```bash
  ./fetch_ppa.sh
  ```
 9. Extract all deb packages:

  ```bash
  ./extract_debs.sh
  ```

  (WARNING, BELOW NOT TESTED)
 10. Move all folders from `C:\MinGW\msys\1.0\home\%USERNAME%\ppa\opt\mingw32` to `C:\MinGW\mingw32\`

 11. Download and extract [lmms source](https://github.com/LMMS/lmms/archive/master.zip) to `%USERPROFILE%\lmms`

 12. Start build with MinGW environment from Command Prompt (cmd):

 ```batch
 cd lmms
 mkdir build target
 cd build
 cmake -G "MinGW Makefiles" .. -DCMAKE_INSTALL_PREFIX=../target/
 ```

 13. Remove CMakeCache file after making changes:
 ```
 del CMakeCache.txt
 ```
![image](https://cloud.githubusercontent.com/assets/6345473/5543662/6ef906a6-8ac5-11e4-959d-f8b954f6f999.png)
 

 FIXME - Can't find Qt4