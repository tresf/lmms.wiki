 * Download CMake for Windows, add to path
 * Download Mingw for Windows (online installer)
  * mingw-developer-toolkit
  * mingw32-base
  * mingw32-gcc-g++
  * msys-base
 * Download [`fetch_ppa.sh`](https://gist.githubusercontent.com/tresf/445828d7da04d2cc8d26/raw/63494adf7ebbf48ec3a1cf6b76b5536af64c74cd/fetch_ppa.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 * Download [`extract_debs.sh`](https://gist.githubusercontent.com/tresf/445828d7da04d2cc8d26/raw/46c88c892c3db8d1f7b0491def3d2d6413818be6/extract_debs.sh) to `C:\MinGW\msys\1.0\home\%USERNAME%`
 * Open msys `C:\MinGW\msys\1.0\msys.bat`
 * chmod +x *.sh
 * Run `./fetch_ppa.sh`
 * Run `./extract_debs.sh`
 * Clone git repo
 * 