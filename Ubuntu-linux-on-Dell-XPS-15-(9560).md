These are my notes to get Ubuntu working on a Dell XPS 15 (9560, early 2017). At this point, I have Ubuntu 16.10 running, dual boot with Windows 10 Pro, and it works fine. 

Getting it to work is not rocket science, but it's not trivial either. You need to be a bit comfortable with linux and the command line. 


## Useful links

* [Dell Windows Recovery Image](http://www.dell.com/support/home/us/en/19/Drivers/OSISO/WT64A). Create Windows installation media for your Dell device

* [Ubuntu on Dell XPS 15 9560 (Early 2017)](https://bbs.archlinux.org/viewtopic.php?id=223056)

## Prep work with Windows

1. Plug the power cord into the laptop

1. Start laptop and go through the [Windows 10 set up process](http://www.dell.com/support/manuals/us/en/19/xps-15-9560-laptop/XPS-15-9560-SetupAndSpecifications/Set-up-your-computer?guid=GUID-F6379111-C2C3-4CBB-8CD6-ABE298AB0ED9&lang=en-us)

1. Go to the [XPS 15 9560 drivers](http://www.dell.com/support/home/uk/en/ukdhs1/product-support/product/xps-15-9560-laptop/drivers) webpage and update the BIOS (version 1.1.3 at the time of this writing)

1. Other driver updates
   * Graphics card: nVidia n17P-G0

1. Change SATA Operation so that Ubuntu can see the SSD
   1. Login into Windows 10, and set up Safe Mode: "Change advanced Startup Options" -> "Restart Now" -> "Troubleshoot" > "Advanced options" > "Startup Settings" > "Restart"
   1. Boot laptop and press F12 -> BIOS Setup
   1. System Configuration -> SATA Operation
   1. Change SATA Operation from "RAID On" to "AHCI"
   1. Apply and Exit. This will reboot the laptop, and provide several boot options
   1. Choose "4. Safe Mode"
   1. "Start" -> "Windows System" -> "Control Panel" -> "Device Manager". Check that the "IDE ATA/ATAPI controller" is "Intel(R) 100 Series/C230 Chipset Family SATA AHCI Controller"
   1. Reboot normally. This should boot into the regular Window 10
   1. If you reboot and go into the BIOS, SATA Operation should still be AHCI

## Installing Ubuntu

1. Create a bootable USB stick with Ubuntu Live (currently 16.04 LTS). You can do it from [Windows](https://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows) or [Linux](https://www.ubuntu.com/download/desktop/create-a-usb-stick-on-ubuntu)

1. Boot the laptop with the USB stick (you need to press F12 while booting, and then select the USB stick from the BIOS menu)

1. Launch Ubuntu Live with "Try Ubuntu without installing"

1. Click on "Install Ubuntu 16.04.1 LTS" to start installation

1. Select language (e.g. English)

1. Select whether you want to connect to Wifi (in my case I couldn't, because it doesn't give you the option to enter the Wifi username)

1. Select "Install third-party software for graphic and Wi-Fi hardware, Flash, MP3 and other media"

1. Check "Turn off Secure Boot" and enter a password that you'll need later

1. In "Installation Type", it should have detected the existing Windows installation, and offer to install Ubuntu alongside (dual boot).

1. Now you'll see the partitions in your drive. Select the main one, that contains Windows, and reduce it to make space for Ubuntu. For example, I reduced the Windows space to 50 GB, and left the rest for Ubuntu.

1. The [rest of the steps](https://www.ubuntu.com/download/desktop/install-ubuntu-desktop) (time zone, keyboard layout, login name and password) is straightforward, just complete them.

1. After the system installs, you will have dual boot. Boot into Ubuntu, login and now you can upgrade to 16.10 (you don't have to, if you want to have LTS support, but I did).

       sudo do-release-upgrade

## Upgrading things

### Graphics card driver

By default, Ubuntu uses the noveau driver. You can switch to the nVidia driver

    sudo apt-get install nvidia-375

This will ask you for permission to deactivate Safe Booting, as it's a third-party driver. You'll have to provide a password, the system will reboot, boot up into a configuration mode that will ask whether you want to deactivate Safe Booting, and ask for said password.

The nVidia driver seems to work fine, and provides GPU acceleration. (See [Suspend](https://github.com/rcasero/doc/wiki/Ubuntu-linux-on-Dell-XPS-15-(9560)#suspend) for problems with waking up after suspend).

## Fixing problems

### Touchpad

Moving your hand near the touchpad can cause the mouse pointer jump to the bottom left corner of the desktop and open the Trash. Sometimes, it also makes your cursor jump back so that you type in the middle of the sentence. To fix this problem, [Juan Hernández suggests](https://bugs.launchpad.net/ubuntu/+source/xorg/+bug/1574667/comments/32) replacing `xserver-xorg-input-synaptics` with `xserver-xorg-input-libinput`

    sudo apt-get install xserver-xorg-input-libinput
    sudo apt-get remove --purge xserver-xorg-input-synaptics
    sudo reboot

## Outstanding problems

### Suspend

Suspend works, but after waking up

* the graphics are messed up. The desktop will show blocks of random colours
* bluetooth stops working. `sudo service bluetooth restart` doesn't solve the problem

You can reset the broken functionality by logging out and in again.

## Install Windows 10 Pro as guest on VirtualBox with Ubuntu as host

### Creating the recovery disk

1. Boot the laptop into Windows from the dual boot menu.

1. [Create a Dell Windows Recovery Image on a USB stick](http://www.dell.com/support/home/us/en/19/Drivers/OSISO/WT64A).

1. Restart the laptop, and this time boot into Ubuntu.

1. Launch "Disks" from the dash. This will show your internal drive and the USB stick that you have just created. 

1. Click on the USB drive, and then click on the top-right menu, and select "Create Disk Image". Name the image file e.g. `windows_recovery.iso` and place it in `Downloads`. 

### Running the pre-installed Windows 10 Pro from Ubuntu using VirtualBox

SECTION IN PROGRESS

Basically, we are going to install VirtualBox in Ubuntu and follow GreenAsh's [Running a real Windows install in VirtualBox on Linux](http://greenash.net.au/thoughts/2016/02/running-a-real-windows-install-in-virtualbox-on-linux/) instructions.

First, we want to install VirtualBox

1. Install [VirtualBox](https://www.virtualbox.org/)

       sudo apt-get install virtualbox

1. Launch VirtualBox

Now we install the Extension Pack (Guest additions) so that we can mount USB 2.0 and 3.0 devices, and other extended functionality.

1. Install the [Oracle VM VirtualBox Extension Pack](https://www.virtualbox.org/wiki/Downloads) that corresponds to your version of VirtualBox (it may be an "Old version"). For example, I have VirtualBox 5.1.6. 
 1. I go to "VirtualBox Older builds" -> "VirtualBox 5.1 (active maintenance)". 
 1. I look for section "VirtualBox 5.1.6", and download the "Extension pack". 
 1. This downloads the file `Oracle_VM_VirtualBox_Extension_Pack-5.1.6-110634a.vbox-extpack`.
 1. Click on the file, which gives you the option to install the Extension Pack. Click on "Install".
 1. Accept the licence and provide your password.

1. Add yourself as a VirtualBox user by running on a terminal

       sudo adduser $USER vboxusers

1. Log out of Ubuntu and log in again.

Now, we are going to connect VirtualBox to the Windows 10 Pro installation that came with the laptop.

1. Reboot, and press F12 during the Dell logo to enter the BIOS configuration.

1. Check that you have Secure Boot -> Secure Boot Enable -> Disabled.

1. Save and exit, and boot into Ubuntu.

1. Install gparted

       sudo apt-get install gparted

1. Run gparted and write down the partitions used by Windows. In my case, it was partitions `/dev/nvme0n1p1` (`/boot/efi`), `/dev/nvme0n1p3` (OS / "Windows C drive"), `/dev/nvme0n1p4` (WINRETOOLS).
 * We ignore `/dev/nvme0n1p2` (Microsoft reserved partition), `/dev/nvme0n1p5` (Image) and `/dev/nvme0n1p6` (DELLSUPPORT).

1. Launch VirtualBox (you shouldn't have any virtual machines here), and go to File -> Preferences. Rename the default machine folder from "/home/YOUR_USER_NAME/VirtualBox VMs" to "/home/YOUR_USER_NAME/VirtualBox_VMs". Rename the "/home/YOUR_USER_NAME/VirtualBox VMs" folder on your filesystem too, if it already exists. The reason for this is that whitespaces cause problems if you forget quotes, etc.

1. Create the "raw disk", which is a file with a pointer to the actuall Windows partitions

       sudo VBoxManage internalcommands createrawvmdk \
       -filename "/home/rcasero/VirtualBox_VMs/win10pro.vmdk" \
       -rawdisk /dev/nvme0n1 \
       -partitions 1,3,4

THIS IS NOT WORKING YET, check this link

http://www.virtualbox.org/manual/ch09.html#rawdisk

1. Change the owner and group of the pointer files, so that you can use them as a user and not superuser

       sudo chown YOUR_USER_NAME:YOUR_USER_NAME VirtualBox_VMs/win10pro*

After creating that pointer to the actual Windows partitions, we create a virtual machine for Windows 10 Pro in VirtualBox.

1. On VirtualBox, click on "New"

1. Set Name = "Windows_10_Pro", Type = "Microsoft Windows", Version = "Windows 10 (64-bit)".

1. Set Memory Size, e.g. 4096 B = 4 GB.

1. In "Hard drive", select "Create a virtual hard disk now".

1. Select as type "VDI (VirtualBox Disk Image)"

1. In "Storage on physical hard disk", select "Dynamically allocated"

1. In "File location and size" enter e.g. "Windows 10 Pro" and "50 GB", and press "Create".

1. In the "Oracle VM VirtualBox Manager" you will see your new "Windows 10 Pro" virtual machine. This virtual machine is "Powered Off". 


## OLD STUFF

1. Create an ISO file of the USB stick (Dell's rescue USB is called DELLRESTORE).

       dd if=/media/YOUR_USER_NAME/DELLRESTORE of=~/Downloads/windows_recovery.iso

1. Launch VirtualBox.


Now you have created a bare-bones disk prepared to receive Windows 10 Pro, but with nothing on it. 

The tricky bit will be to install Windows only with the recovery USB. A URL with pertinent info

https://forums.virtualbox.org/viewtopic.php?t=33356

Even better, how to access your already installed Windows from VirtualBox

http://greenash.net.au/thoughts/2016/02/running-a-real-windows-install-in-virtualbox-on-linux/