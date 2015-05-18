**Features and fixes:**
  * General Improvements
   * Build support for Haiku (BeOS) Operating System
   * Better handling of corrupt projects/presets
   * MIDI export support, better track naming on MIDI import
   * Dedicated folders for plugins, instrument patches (#1807)
  * Folders/Paths
   * Make templates folder configurable
  * FX Mixer
    * Added "Remove unused channels" feature
    * Added Mixer "solo" mode
    * Shortcut `SHIFT + INSERT` adds new channel
  * New Instruments:
    * Gig Player -  Plays Giga Sample Banks (similar in usage to SoundFont files) ([screenshot](https://cloud.githubusercontent.com/assets/6345473/5733347/b13b671a-9b6f-11e4-8fa8-a1cedd6c35ee.png))
  * New FX Plugins
    * Equalizer plugin - A new native parametric graphic EQ effects plugin ([screenshot](https://cloud.githubusercontent.com/assets/6345473/5733272/a78012d0-9b6e-11e4-9989-e631cc64848d.png)
)
    * New Bitcrush effects plugin ([screenshot](https://cloud.githubusercontent.com/assets/6345473/5733291/102a59c6-9b6f-11e4-936c-4f95c645f1db.png))
    * New Crossover EQ plugin (can be used as a tonestack) ([screenshot](https://cloud.githubusercontent.com/assets/6345473/5733367/e3a59892-9b6f-11e4-8d2b-a008622fcd68.png))
  * Sample exact models/controllers
   * Supported by FX mixer, Instrument VOL knob, Amplifier FX plugin, WaveShaper, LFO Controller, Dual Filter, BassBoost
   * Allows smooth sidechaining with peak controller
   * Allows AM modulation with LFO controller
  * Track Enhancements:
    * Add ability for instruments to ignore "master" pitch slider
    * Quick FX Mixer assignment from track context menu
    * Added Automation Track pattern "flip" (horizontal/vertical)
    * Better thumbnails/previews of Piano Roll patterns
    * Added Step cloning in Beat/Bassline Editor ([screenshot](https://cloud.githubusercontent.com/assets/6345473/6612600/bc919dec-c855-11e4-8584-f47b7b04cf12.png))
  * UI Improvements
    * Range Select in Song Editor
    * Group copy/move in song editor
    * Better collection and displaying of startup errors (both GUI and CLI)
    * Better name handling for copied patterns
    * Allow the disabling of ".bak" files
    * Piano Roll shortcut `Alt+Left`/`Alt+Right` switches between Piano Roll patterns
    * Better incompatible theme detection (forces minor version check)
    * Recursive sample/preset/project searching in File Browser
    * Add X/Y pad to Delay FX plugin ([screenshot](https://cloud.githubusercontent.com/assets/7412852/6128388/2eb0cd2a-b12d-11e4-87dd-97baadca3017.png))
    * Added deselect shortcut support for Piano Roll (`CTRL + SHIFT + D`)
    * Adjacently insert cloned tracks (#170)
    * Status message on splash screen during load (#1696)
    * Display plugin information for native plugins (#1985)
  * Bug Fixes
    * "Code profiling" driven performance and bug fixes
    * Fix AudioFileProcessor redraw issues
    * Fix maximize/restore window behavior in Song Editor when opening track
    * Fix crash when moving channels (#1584)
    * Fix noise at end of some sample previews
    * Fixed position of "Factory Presets" file divider in file browser
    * Disable VST instrument previews (prevents crashes)
    * Fix several color/display/cursor/sizing issues
    * Moving play cursor changes beat/bar/ticks display
    * Fix Nescaline high-note crash
    * Fix exporting crash on some locales/languages
    * Fix crash when deleting Beat/Bassline Pattern during playback
    * Fix fine-tuned note position when copying/pasting
    * Fix output range/NaNs in SFXR instrument (#1879)
    * Better clamping behavior in automation editor (#1907)
    * Fix distorted sound with Multiband EQ
    * Fix opening projects with non-ASCII characters in the name (#1995)
    * Prevent running as root on Linux / Unix / Mac (override available)
  * Languages/Locale
    * Better handling of non-ASCII (Latin1) characters (#1325)
    * Improved Chinese translation
    * Improved Russian translation
    * Added Swedish translation

---

**Known issues with this release:**
 * Windows
  * Software fails to load on some systems (Please see bug #1173, #512)
  * No sound/distorted sound on some systems (Forum topics [#604](https://lmms.io/forum/viewtopic.php?f=3&t=604) [#283](https://lmms.io/forum/viewtopic.php?f=3&t=283))
 * Apple
  * Runs on OS X 10.7 "Lion" and higher only (Please see bug #1270)
  * MIDI controllers do not work on Apple (Please see bug #1153)
  * VST plugins (`.dll`) do not work on Apple (Please see bug #698)
  * SoundFonts (`.sf2`) do not work on Apple (Please see bug #649)
  * Projects open to a blank project every time when opened from Finder or Desktop (Please see bug #665)
  * ZynAddSubFX "Show GUI" button does not work on Apple (Please see bug #703)
  * Fixed crash when something happens