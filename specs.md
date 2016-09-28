# Specifications

## What features must a live performance plugin host offer?

* Play Songs
  * Choose various instruments (plugins)
    * configure plugin-browser (custom one in Bitwig-style?)
    * configure plugin-loader (Carla as default?)
  * Choose MIDI devices, channels, note range for any instrument
  * Assign MIDI CCs to any instrument control (including MIDI learn)
  * Choose presets for instruments
  * Assign MIDI CCs to generic actions 
    * load presets
    * enable/disable connections
    * bypass plugins
    * Show documents (notes, chords, lyrics, ...)
    * run system commands
  * Assign MIDI CCs to GUI components
* Switch Songs
  * load plugins
  * switch fast (no waiting time between songs in a live performance)

## What features could a live performance plugin host offer?
* Detect crashed plugins, automatically reload them
* Sync song between multiple devices (Band leader switches song for the whole band)
* Exchange songs / sets with other users
  * Don't hardlink plugins, better "describe" them, so that e.g. pianoteq will be replaced by another piano for another user
* Analyze the spectrum of plugins, give hints on how to equalize sounds. 

## User interface should 
* be easily accessible with MIDI / Notebook Touchpad
* need as little interaction as possible during a performance
* be prone to unintentional interaction