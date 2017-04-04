* [`Xcode>=4.6.3`](http://stackoverflow.com/a/10335943/3196753)*
   > \* If recently upgraded OS make sure your XCode isn't outdated by running `open -a XCode`, or via [Applications](https://cloud.githubusercontent.com/assets/6345473/13099744/670d5dfa-d503-11e5-85c3-ad2c99e55c2d.png).

* Xcode Command Line Utilities*
   ```bash
   sudo xcode-select --install
   sudo xcodebuild -license
   ```
   > \*Alternately via Applications, Xcode, Xcode Preferences menu, Downloads tab, Command Line Tools, Install

* [Homebrew](https://brew.sh/)*
   ```bash
   ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
   ```
   > \*Alternately, you may use [MacPorts](https://macports.org/) instead.

* [Libraries](Compiling#libraries)
   ```bash
   brew install cmake pkgconfig fftw libogg libvorbis libsndfile libsamplerate jack \
   sdl stk portaudio node fltk qt55
   ```



