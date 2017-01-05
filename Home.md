# Introduction
## ADSB Signals
You will be able very easily and for a modest cost (about fifteen euros - except Raspberry -) to catch the positioning signals emitted by the planes which pass over your head 'To 400 km in the neighborhoods!).

ADS-B is an acronym meaning "Automatic Dependent Surveillance - Broadcast". It is a "cooperative" system for monitoring air traffic. The basic idea has come from the fact that it is much simpler for an airplane in flight to know its own position (via the use of GPS signals in particular) than from the ground. This position (and other information) is thus transmitted regularly from the aircraft (equipped with a dedicated beacon) to the ground stations (notably at the airport level), which can then do without much more expensive radars And much less accurate. The transmission frequency used is 1090 MHz for messages of a size of 112 bits.

## SDR
SDR is an acronym (still one ...) meaning "Software Defined Radio" or Radio Software. Traditionally a radio receiver is indeed made up of a lot of electronics (oscillators, filters ....) Making it possible to realize the different treatments necessary to listen to the signals on a loudspeaker. A so-called "software" radio restricts the electronics to the strict minimum, namely the digitization of the signals by an analog-digital converter and delegates all other processing (filtering, demodulation ...) to the Software.



# Installation
## Components
* [**"Diamond Crown" USB-Dongles**](https://shop.jetvision.de/epages/64807909.sf/en_GB/?ObjectPath=/Shops/64807909/Products/53200), With its integrated circuits RTL2832 and R820T which offer maximum sensitivity with an optimum range.
* [**"SCO-1090-MCX" Antenna**](https://shop.jetvision.de/epages/64807909.sf/en_GB/?ObjectPath=/Shops/64807909/Products/67120) (1090 MHz), 3 m Cable, MCX Plug for ADS-B USB Dongle
* **Raspberry PI**, version 2 minima

## Installation on Raspberry PI
It is necessary at first to uninstall the "PulseAudio" package:
>     sudo apt-get remove --purge pulseaudio 
>     sudo apt-get autoremove 
>     rm -rf /home/pi/.asoundrc /home/pi/.pulse


The next step is to "black-list" the TNT Tuner drivers so that the basic function is disabled when the key is inserted.
This operation is carried out simply by editing (or creating) a file in the following way:
>     sudo nano /etc/modprobe.d/raspi-blacklist.conf

And by adding the following lines:
>     # desactivation des drivers par defaut du dongle RTL
>     blacklist dvb_usb_rtl28xxu
>     blacklist rtl_2832
>     blacklist rtl_2830

### Installation RTL-SDR Software
>     sudo apt-get install git build-essential cmake libusb-1.0-0-dev
>     sudo git clone git://git.osmocom.org/rtl-sdr.git
>     cd rtl-sdr
>     sudo mkdir build
>     cd build
>     sudo cmake .. -DINSTALL_UDEV_RULES=ON
>     make
>     sudo make install
>     sudo ldconfig

Then reboot:
>     sudo reboot

Now we can connect the USB stick. Let's launch a test to verify that everything has been taken into account:
>     pi@raspberrypi ~ $ rtl_test

If everything goes well you should see something like this:
>     Found 1 device(s):
>       0:  Realtek, RTL2838UHIDIR, SN: 00000001
>     
>     Using device 0: Generic RTL2832U OEM
>     Found Rafael Micro R820T tuner
>     Supported gain values (29): 0.0 0.9 1.4 2.7 3.7 7.7 8.7 12.5 14.4 15.7 16.6 19.7 20.7 22.9 25.4 28.0 29.7 32.8 33.8 >    >     36.4 37.2 38.6 40.2 42.1 43.4 43.9 44.5 48.0 49.6 
>     Sampling at 2048000 S/s.
> 
>     Info: This tool will continuously read from the device, and report if
>     samples get lost. If you observe no further output, everything is fine.
>     
>     Reading samples in async mode...

### [Installation dump1090](https://github.com/antirez/dump1090)
>     pi@raspberrypi ~ $ git clone https://github.com/antirez/dump1090.git
>     pi@raspberrypi ~ $ cd dump1090/
>     pi@raspberrypi ~/dump1090 $ make
>     pi@raspberrypi ~/dump1090 $ chmod +x dump1090


## Schéma logique
![](https://www.lucidchart.com/publicSegments/view/0703d871-9565-442d-aec9-86ed37c67c6d/image.png)