### So.. what do we need to connect our Unamiga Reloaded/ITX to the internet? 

Well, that's the thing that we will discuss here. The ESP module that is available on the Unamiga Reloaded has standard firmware that allows Hayes 1200 AT commands. This firmware is only compatible with the NEXT core. The minimig core does not and will not work with this firmware. That's why you must decide... What core will you use to connect to the internet using the ESP module, the NEXT core, or the Minimig core.

In case you don't want to touch the original firmware, please close this page :). The purpose of this guide is to help you with the ESP8266 configuration in order to use it with the minimig core. Something that primary looks easy but's not trivial at all.

### So what do we need for this?

**1-We need to have access to a Linux distribution. I recommend Ubuntu distribution for this work.**

You might ask WHY??? because we can not map the connection between the firmware and the usb to serial programmer using Windows OS, we can flash the Slip firmware using the graphical ESP programmer with Windows OS but we cannot access to the firmware configuration, only Linux-based allows us to map a serial device into a network device (see slattach command reference).

**2-In the case of the ESP-01** (available on the Unamiga Reloaded) we will need a USB to serial adapter, these ones are pretty cheap. Something similar to this, [ESP PROGRAMMER](https://es.aliexpress.com/item/32693314450.html?spm=a2g0o.productlist.0.0.53b459f6lmGwKz&algo_pvid=ec71bcbf-3ae8-4ac8-a950-ce682aefcc11&algo_exp_id=ec71bcbf-3ae8-4ac8-a950-ce682aefcc11-5&pdp_ext_f=%7B%22sku_id%22%3A%2266421586488%22%7D&pdp_pi=-1%3B1.82%3B-1%3B-1%40salePrice%3BEUR%3Bsearch-mainSearch).

**2.1-In the case of the ESP-12E** (available mostly on the Unamiga ITX) we do not need a separated programmer, we can program the firmware directly through the USB connector of the ESP-12E (wemos d1) module, (it already has a serial to use programmer embedded).

**Note:** In some cases, you might need to remove the FPGA module from the Unamiga ITX board in order to flash the ESP module because the TX and RX signals are actively used by the core.

**3-Esptool**
A Python-based, open-source, platform-independent utility to communicate with the ROM bootloader in Espressif chips (ESP8266). This utility will be used to flash the slip firmware into the ESP-01 or ESP-12E device. There are two versions of it, one is python based (recommended) and one is console-based (haven't tried it yet).

**3.1 Python-based installation**
(first, you will need to install python on your Linux distribution).

After the python installation, you can download the Esptool on the official repo: https://github.com/espressif/esptool (click on the green code button and select Download ZIP). Place the ZIP file and decompress it into a folder.

**3.2 Esptool client installation**

This will download the precompiled client without the need for the python installation.

sudo apt-get update -y

sudo apt-get install -y esptool

Once we got the esptool available we will need to flash the firmware. To do that first we need to download the binary files on Martin's slip firmware repository, [here](https://github.com/martin-ger/esp_slip_router/tree/master/firmware) https://github.com/martin-ger/esp_slip_router/tree/master/firmware. Inside that folder there are two precompiled binary files. One is the 0x00000.bin which is used to put the flash of the ESP device in blank. The other one is the current firmware that we need to flash, the 0x10000.bin  file.

So download those two files into the ESPtool directory (in case you are using the python version), or in case you are using the native client, just download them and place them into a new folder called firmware.

Now the first tricky part of this is that we need to know which is the USB device the Linux kernel has set to the usb to serial converter (no matter if the ESP-01 or the ESP-12E). To get this information we can run the ls command, like this:

ls -l /dev/ttyUSB*

This will display all the ttyUSB devices, for example, if the Linux kernel has set the device to the ttyUSB4 the command will return:

crw-rw---- 1-root dialout 188, 30 mar 18 00:00 /dev/ttyUSB4

Now that we know which is the port of the USB to the serial programmer we can flash the two firmware into the ESP module with the next command:

esptool.py --port /dev/ttyUSB4 write_flash -fs 8m 0x00000 firmware/0x00000.bin 0x10000 firmware/0x10000.bin

Then, if the flashing goes OK, we need to map the serial device into a network address using the slattach. This is well documented on Martin's slip repository but I will put here an example of how to use it.

sudo slattach -L -p slip -s 115200 /dev/ttyUSB4&

sudo ifconfig sl0 192.168.240.2 pointopoint 192.168.240.1 up mtu 1500

**Note that there will be no output when you run those two commands.**

Then we can telnet to the IP address of the sl0 interface which is the telnet 192.168.240.1 7777

Once you have correctly connected to the ESP device through the telnet command firstly you will need to set the SSID configuration of your router. Use these commands to set it.

CMD>set ssid <the name of your SSID> 

CMD>set password <wifi password> 

CMD>set use_ap 0


**Once you have configured this, we can follow up with additional configuration.**

CMD>set bitrate 38400

CMD>set speed 160

CMD>portmap add TCP 23 192.168.240.2 23

CMD>save

CMD>reset

Now with this setup, we will be able to connect through port 23 (telnet) instead of the 7777 one.

### Final comments

That was the "hard" part of the setup, as for the easy part (workbench setup), please note that in the case of the Unamiga Reloaded (only) the sd card shipped already has the Genesys stack configured for this modules. So it should run/work directly by calling the Genesys stack and by clicking on the connect button.

In case you are using a custom workbench setup, then you will need to install the Genesys TCP, set it up correctly (with the keys, etc) and that will be all, please follow the Bruno Antunes guide, the link is on the References section, focus mainly on the workbench software installation.

As for the minimig core, the ESP module is a "modem", once you have set it right, you will first "dial-in" to connect to the internet, and then, you can use web browsers like aweb or even connect to the IRC! with the Unamiga Reloaded/ITX.

### References

The information used to build this guide has been taken from:

the Bruno Antunes blog, [here](https://blog.nootch.net/post/amiga-bbs-online-2019/) https://blog.nootch.net/post/amiga-bbs-online-2019/ (all copyrights to him :)). 

The Martin's slip repository, [here](https://github.com/martin-ger/esp_slip_router) https://github.com/martin-ger/esp_slip_router.

There is a cool Spanish guide (not unamiga reloaded related) made by my friend Primy which also explains the process for the Mist FPGA device, [here](https://www.va-de-retro.com/foros/viewtopic.php?t=8351) https://www.va-de-retro.com/foros/viewtopic.php?t=8351

### Important note

This is a work in progress, several testing must be made but it should work as-is. I take no responsibility for any damage to any equipment that results from the use of this guide. USE AT YOUR OWN RISK!

Don't forget to buy me a kofeeeeee!

[![ko-fi](https://www.ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H2H51MPWG)