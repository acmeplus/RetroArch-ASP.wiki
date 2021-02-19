# Installation

1. Download the latest release from the [releases page](https://github.com/acmeplus/RetroArch-ASP/releases) (e.g. current release for the ASP is [RetroArch v1.9.0 beta1 for ASP](https://github.com/acmeplus/RetroArch-ASP/commit/d2d1d7a63900ead9741ce308f90a2bf9359bbcff))
2. Extract the binary release zip file (e.g. retroarch_asp_beta_20210217.zip) using your favorite unzip tool
3. Put the contents of the extracted retroarch_asp_beta_20210217 folder into the root folder of your usb key (your usb key should have the retroarch and roms folders)
4. Add your roms to the roms directory
5. Enjoy

# Running RetroArch on the ASP

After the installation is done retroarch binary will be located at [USB-DRIVE]/retroarch/bin/retroarch. However, in order to run it properly on the ASP you need to call the configuration, the retroarch Libretro core, and the actual rom you need.

There are wrapper scripts for the most common cores in the same binary folder. So if your USB system is using emuinfo.txt to launch emulators, you just need to add an entry to those scripts in the following form:
```
ngp
/mnt/hdisk/retroarch/bin/ngp
pcfx
/mnt/hdisk/retroarch/bin/pcfx
segacd
/mnt/hdisk/retroarch/bin/segacd
pcsx
/mnt/hdisk/retroarch/bin/pcsx
fbneo
/mnt/hdisk/retroarch/bin/fbneo
neocd
/mnt/hdisk/retroarch/bin/neocd
```

And to call a particular core and rom, you need to add a dedicated entry in rominfo.txt like:
```
ID=mygame
EMU=neocd
PATH=/mnt/hdisk/roms/neocd/myromfile
```

Finally, you have to make sure your game is listed in the dedicated local/English/games.ini like:
```
[GAME]
[ID]=<42>
[TIME]=< >
[TYPE]=< >
[NAME]=<  >
[DIR]=<mygame>
[GAME\]
```


Notes:
* Additional cores:
There are some libretro cores included in this package, but if you want to test other systems you can download them from libretro nightly build (armv7-neon-hf): [libretro nightly](https://buildbot.libretro.com/nightly/linux/armv7-neon-hf/latest/)

* BIOS files:
Some systems require dedicated bios files. Please read the libretro documentation for each core to determine which bios files you may need ([see here](https://docs.libretro.com/library/pcsx_rearmed/))