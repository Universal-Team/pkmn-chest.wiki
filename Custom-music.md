By placing a `sound.msl` file in your theme folder and selecting `Theme` as the music in settings you can play custom background music.


## Where to get
You can create a `.msl` file from `.mod`, `.it`, `.s3m`, and `.xm` module files. You can find lots of modules on [The Mod Archive](https://modarchive.org/index.php) or make your own in a tracker such a [OpenMPT](https://openmpt.org).

## Converting a module to a `.msl`
- Install `mmutil` from [devkitPro pacman](https://devkitpro.org/wiki/Getting_Started)
- Run `mmutil [file.mod] back.wav click.wav -d -osound.msl`
  - (replace `[file.mod]` with the name of your file)
  - You can download the default [back.wav](https://github.com/Universal-Team/pkmn-chest/blob/master/sound/back.wav?raw=true) and [click.wav](https://github.com/Universal-Team/pkmn-chest/blob/master/sound/click.wav?raw=true) from the repo
  - You ***must*** include the `back.wav` and `click.wav` in order to have sound effects, they can be replaced with custom ones too though. I think they can be basically any .wav file, though try to keep them small.