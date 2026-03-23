USB-Botbase can be used instead of sys-botbase if you are having trouble maintaining a stable Wi-Fi connection. Keep in mind that Wi-Fi can be unstable even if your internet speed is excellent.

## Setup  
To use USB-Botbase:

1. Download [USB-Botbase](https://github.com/fishguy6564/USB-Botbase).
1. Download and use [Zadig](http://www.unitrunker.com/zadig.html) to install the libusbK driver for your Switch.
1. Download and install [libusb filters](http://www.mediafire.com/file/wdx5lu4c37sm1cv/libusb-win32-devel-filter-1.2.6.0.exe/file).
1. Copy the contents of the extracted USB-Botbase folder to the root of your SD card.
1. Reboot to payload, boot back into Atmosphere, then connect your Switch via a USB cable to your computer.
1. Open Zadig, click on "Options" -> "List all devices".
1. Select "Nintendo Switch", choose libusbK, click "Replace/Reinstall". Your driver should now be libusbK instead of WinUSB.
1. Open the libusb filter wizard, click "Install a device filter", select your Nintendo Switch.
1. On your computer, go to ``Start > Device Manager``, scroll down until you see ``libusbK Devices``, right click your device, select ``Properties``, and make note of your USB port without the leading zeroes. This should replace the ``Port`` key inside your config when setting up a bot.
1. The ``Protocol`` key inside your config should be set to ``1`` to reflect USB connections.

Note: If you are only using USB-Botbase instead of sys-botbase, it is recommended to remove ldn_mitm. This sys-module is unnecessary since it is for Wi-Fi communications.