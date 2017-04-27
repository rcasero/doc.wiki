These are my notes to make the dual printer/scanner Epson XP-102 work in Ubuntu 17.04 (zesty). They can probably be applied to other Epson machines.

The XP-102 has no network interface, only USB:
* The printer works out of the box
* The scanner doesn't

I followed a series of trial-and-error steps until it worked. I cannot guarantee these are all necessary.

## Install Epson drivers and `iscan`

1. Go to [Epson drivers download page](http://download.ebz.epson.net/dsc/search/01/search/?OSC=LX), and search for your printer, e.g. `Enter product name` = `xp-102`, `Operation System` = `Linux`.

1. Click on `Download` for the `Scanner Driver`.

1. This opens "Download Scanner Driver  All-in-one package". Scroll down and click `Accept` and `Package Download Page`.

1. This opens "Linux Scanner Driver Download". Click on `Download` for the deb 64bit(amd64) package.

1. This downloads file `iscan-bundle-1.0.4.x64.deb.tar.gz` to `~/Downloads`.

1. Untar the file

       cd ~/Downloads
       tar xvzf iscan-bundle-1.0.4.x64.deb.tar.gz

1. Install the corresponding .deb packages

       cd iscan-bundle-1.0.4.x64.deb
       sudo ./install.sh

## Prevent interference between `epson2` and `epkowa` backends

The scanner will work with the `epkowa` backend, but `epson2` will interfere. You can see this because running

    scanimage -L

will identify the device both as `epkowa` and `epson2`.

1. To avoid this, edit `/etc/sane.d/dll.conf` and comment out `epson2`, i.e.

       #epson2

1. You don't need to add `epkowa` because that's already in file `/etc/sane.d/dll.d/iscan`,

       # iscan -- enables the SANE backend(s) required
       # Any changes to this file will be lost when upgrading iscan.
       
       epkowa

1. 