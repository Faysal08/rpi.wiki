 In Raspberry Pi / Linux land this COM1 equivalent is found on pins 14 and 15 of the GPIO header and is called /dev/ttyAMA0 (obvious, right?).

Also in Raspberry Pi land, you can use the serial port as a terminal to log in, which is useful if you don’t have a network connection to hand. You can connect to another computer via their serial ports and run a terminal emulator on the other computer and you’ll get a login prompt.

By default the Raspberry Pi uses the serial port for this “console” login and via a software service called “getty”.


### Serial Aliases
   By default mapped to the GPIO pins 14 and 15. So immediately, if you have code that references /dev/ttyAMA0 you’re going 
   to have problems and things aren’t going to work.On other Raspberry Pi’s(Except RPi3)  it will point to the hardware 
   UART and /dev/ttyAMA0

    $ ls -l /dev!

[Default Raspberry PI 2 serial port aliases](https://spellfoundry.com/wp/wp-content/uploads/2016/05/Serial-Device-under-RPi2-default.jpg)





### For non Raspberry Pi 3 machines, remember it’s /dev/ttyAMA0 that is linked to the getty (console) service. So you need to perform this command from a terminal window:
    $ sudo systemctl stop serial-getty@ttyAMA0.service
    $ sudo systemctl disable serial-getty@ttyAMA0.service





### You also need to remove the console from the cmdline.txt. If you edit this with:
    $ sudo nano /boot/cmdline.txt


you will see something like:

> dwc_otg.lpm_enable=0 console=serial0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline fsck.repair=yes root wait


remove the line: console=serial0,115200 and save and reboot for changes to take effect.