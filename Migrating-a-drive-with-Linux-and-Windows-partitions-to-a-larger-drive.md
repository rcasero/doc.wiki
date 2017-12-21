**[This is a document in progress, it's not finished. If you start following the steps before I have figured out how everything works, you are just going to break your system.]**

These notes describe replacing the solid-state drive (SSD) on my [Dell XPS 15 with Linux and Windows](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)) by a bigger one, but they could apply to other systems with a Windows/Linux dual boot, whether with a hard drive (HD) or SSD.

**Use at your own risk!**

# What do we want to do?

I have a Dell XPS 15 with a 512 GB SSD, and would like to upgrade it to a 1TB Samsung SSD.

I have the original Windows 10 Pro install that came with the laptop. I shrunk the Windows partition to make space for Ubuntu. Now the laptop has `grub2` dual boot with Windows or Linux. I sometimes launch the native Windows from Linux using a VirtualBox raw disk configuration, as described in ["Ubuntu linux on Dell XPS 15 (9560)"](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)).

There are two main steps:
1. Clone the old SSD to the new SSD
1. Expand the Windows and Linux partitions without breaking the boot system

# Dell warranty considerations

(This is only of interest for people who own a Dell XPS, the rest can skip this section).

I cannot give legal advice, so check with Dell for your particular machine. I had heard that opening the laptop would break some internal seals, and then the warranty would be void. But I asked Dell specifically about that, and a representative told me that replacing the SSD would not void the laptop's warranty. Only the new SSD would not be covered by Dell's warranty. 

However, I got the laptop via the University, and work in Government research now, so maybe we have some special arrangement. I don't know. 

# Clone the old SSD to the new SSD

1. [Decrypt your Ubuntu home directory](https://web.archive.org/web/20141225023419/http://virtually-a-machine.blogspot.com/2010/08/howto-disable-ecryptfs.html) if it's encrypted.
1. [Create an Ubuntu install USB stick or DVD](https://tutorials.ubuntu.com/tutorial/try-ubuntu-before-you-install#0). 
   * I would definitely avoid 17.10, which has been released with serious bugs (e.g. [BIOS corruption in Lenovo laptops](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1734147), but also random broken programs in my experience). Ubuntu 17.04 is more stable, but `gparted` doesn't e.g. finish resizing or partition repair operations. To me, for repartitioning, what works is Ubuntu 16.10.
1. Boot the laptop with it (in the initial Dell boot screen, press F12 to go to the boot menu, where you can select booting from the USB stick or DVD).
1. Plug in an external drive that is at least as big as your SSD.
1. Connect the laptop to the internet, using Wifi or an ethernet cable.
1. In Ubuntu, launch "Software & Updates". Enable "Ubuntu Software" -> "Community-maintained free and open-source software (universe)". Update the list of packages and close "Software & Updates".
1. From the command line,

       sudo apt install pv
1. Make a copy of your old SSD to an external drive with `pv`. For example, in the Dell XPS 15, Ubuntu names the drive `/dev/nvme0n1`. If the external drive is mounted as e.g. `/dev/sdb`, then run

       sudo bash -c 'pv </dev/nvme0n1  >/dev/sdb'
   This will give you a progress bar and ETA when it finishes. For me, cloning a 512 GB SSD to an external drive with USB-C gave an ETA of 1 h. Note that if instead you run `pv` directly, you'll get a `bash: /dev/nvme0n1: Permission denied` error.
1. Power down the laptop.
1. Open the laptop from the back
   * You need a T5 Torx driver to remove the 10 small screws around the edges of the laptop's base.
   * You need a small Phillips screwdriver to remove the two larger screws hidden under the small lid that covers the service tag
1. Replace the old SSD by the new one, and screw the base cover back on.
1. Boot again with the USB stick or DVD as before.
1. Clone from the external drive to the new SSD

       sudo bash -c 'pv </dev/sd  >/dev/nvme0n1'
   This took 2 h for me.

# Resize partitions

1. Boot the laptop with the Ubuntu USB stick or DVD.
1. Launch `gparted` with

       sudo gparted
1. Move and resize partitions around so that they absorb the newly available unallocated space. 
   * For example, let the partition order be: `Windows C:`, `Linux`, `New unallocated space`. Select the linux partition and move it e.g. 100 GB to the right. This will leave an extra 100 GB for Windows. Enlarge the linux partition to the right to take over the unallocated space. Then enlarge the Windows partition to take over the 100 GB of unallocated space. Finally, apply the changes.
   * At this point, your boot system has broken, because the linux partition's starting point is no longer where the MBR/UEFI thinks it is. This is expected.

# Reinstall Ubuntu

Quite frankly, the easiest way to make things work again is to simply reinstall Ubuntu. The Ubuntu Live USB gives you several options, such as trying to preserve data files, wipe out the Ubuntu partition and reinstall from scratch, or wipe out the whole drive.

You don't want to wipe out the whole drive if you are dual booting Windows, but you can wipe out the Ubuntu partition, and after a clean install, copy back 

* your home directory files, as they will include both your data and configuration files
* any extra software you put in `/opt`

See [Installing Ubuntu](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)#installing-ubuntu) for details.

# If you forgot to decrypt your home directory before cloning the SSD

If you didn't [decrypt your Ubuntu home directory](https://web.archive.org/web/20141225023419/http://virtually-a-machine.blogspot.com/2010/08/howto-disable-ecryptfs.html) before you cloned your SSD to the external hard drive, now your data files are inaccessible (that's the whole point of an encrypted home directory, so that's expected).

1. Install ecryptfs-utils

       sudo apt install ecryptfs-utils

Access-Your-Private-Data.desktop -> /usr/share/ecryptfs-utils/ecryptfs-mount-private.desktop
README.txt -> /usr/share/ecryptfs-utils/ecryptfs-mount-private.txt
.ecryptfs -> /home/.ecryptfs/rcasero/.ecryptfs
.Private -> /home/.ecryptfs/rcasero/.Private

Instructions

sudo rsync -ax '/media/rcasero/b5bfc76a-d3f9-4a1d-969f-b7c62bb14c62/usr/share/ecryptfs-utils' /usr/share/

sudo rsync -ax '/media/rcasero/b5bfc76a-d3f9-4a1d-969f-b7c62bb14c62/home'/.ecryptfs /home/

sudo rsync -ax '/media/rcasero/b5bfc76a-d3f9-4a1d-969f-b7c62bb14c62/home/rcasero/.ecryptfs' /home/rcasero/

sudo rsync -ax '/media/rcasero/b5bfc76a-d3f9-4a1d-969f-b7c62bb14c62/home/rcasero/.Private' .

ecryptfs-mount-private
