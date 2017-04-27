These are my notes to make the dual printer/scanner Epson XP-102 work in Ubuntu 17.04 (zesty). They can probably be applied to other Epson machines.

Good information in the [SANE wiki](https://wiki.archlinux.org/index.php/SANE).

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

## Permissions

1. I'm not sure this is necessary, but the scanner gets mounted as a device with user `root` and group `lp`. You can find which device it's assigned with

       $ scanimage -L
       device `epkowa:usb:001:002' is a Epson XP-100 Series flatbed scanner

1. Then check the owner and permissions here

       $ ls -l /dev/bus/usb/001/002 
       crw-rw-r--+ 1 root lp 189, 1 Apr 27 20:00 /dev/bus/usb/001/002

1. So, just in case, add yourself to the `lp` group (and the `scanner` group). E.g. for user `rcasero`

      $ sudo adduser rcasero lp
      $ sudo adduser rcasero scanner

1. Then you have to log out and log in.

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

1. After this, you may need to reboot if things are not working yet.

## Testing

1. Now `scanimage` should show something like this

       $ scanimage -L
       device `epkowa:usb:001:002' is a Epson XP-100 Series flatbed scanner

1. You can test that the scanner works with

       $ scanimage -d epkowa:usb:001:002 -T
       scanimage: scanning image of size 2544x3509 pixels at 24 bits/pixel
       scanimage: acquiring RGB frame, 8 bits/sample
       scanimage: reading one scanline, 7632 bytes...	PASS
       scanimage: reading one byte...		PASS
       scanimage: stepped read, 2 bytes... 	PASS
       ...
       scanimage: stepped read, 7 bytes... 	PASS
       scanimage: stepped read, 3 bytes... 	PASS
