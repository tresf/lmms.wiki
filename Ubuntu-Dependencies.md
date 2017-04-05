## Qt5
```bash
sudo apt-get install build-essential cmake libsndfile1-dev libfftw3-dev \
libvorbis-dev libogg-dev libasound2-dev libjack-dev libsdl-dev libsamplerate0-dev \
libstk0-dev libfluidsynth-dev portaudio19-dev libfltk1.3-dev wine-dev \
libxinerama-dev libxft-dev libgig-dev git qtbase5-dev qttools5-dev-tools \
qttools5-dev
```

## Qt4
```bash
sudo apt-get install build-essential cmake libsndfile1-dev libfftw3-dev \
libvorbis-dev libogg-dev libasound2-dev libjack-dev libsdl-dev libsamplerate0-dev \
libstk0-dev libfluidsynth-dev portaudio19-dev libfltk1.3-dev wine-dev \
libxinerama-dev libxft-dev libgig-dev git libqt4-dev 
```

## Additional Dependencies
On some 64-bit systems, you may also need to run*
```bash
sudo apt-get install libc6-dev-i386 gcc-multilib g++-multilib
```

> \*Fixes `compilation terminated. winegcc: g++ failed`