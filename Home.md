![](https://cloud.githubusercontent.com/assets/26486146/24177219/60beea14-0e77-11e7-9600-91ca7fef7df3.png)
![img_1640](https://cloud.githubusercontent.com/assets/26486146/26264428/c97fc27e-3caa-11e7-9152-a6d18937c509.JPG)

Welcome to the espclock wiki!

[Buy It Now! The Blue Model](https://www.tindie.com/products/espclock/espclock-blue/)

[Buy It Now! The White / Clear Model](https://www.tindie.com/products/espclock/espclock-white/)

[Buy It Now! The Red Clock Model](https://www.tindie.com/products/9637/)

Here are some features:

* Full customization for time zones:  You can change the offset for Daylight savings or Std (or none at all) and when it starts and stops.
* Displays Hours, Minutes, Seconds, Tenths, Hundredths of seconds
* WPA2 Security
* Easy setup up: Press the setup button within 5 seconds of power-on to force into AP mode.  Connect to ESP-CLOCK-XXXXX and go to http://192.168.4.1 to configure Wifi settings
* Password protected: Unique to each ESP card, displayed on power on
* Firmware updates:  Can be updated by user remotely
* Fine adjust: Can tune clock by seconds
* Customization for NTP Server and sync interval (minimum of 60 seconds)
* Displays signal strength, last sync, first sync times
* Dim the display for night time
* Can run off of a standard USB Charger power supply
* Can change between 12 and 24 hour mode
* Handles leap seconds


This clock uses the GPIO pins on the ESP8266-01 module to connect to 2 Adafruit 7 segment display backpacks.  A momentary ON switch is also used to put the clock into program mode.  A basic schematic includes a 3.3v regulator, the ESP8266, the two displays and the button.  The clock can use a 5v input such as a USB charger.

Special Thanks to:
<a href="http://www.buxtronix.net/2015/12/esp8266-based-ntp-clock.html">Ben Buxton</a> for his original design and code.<br>
<a href="https://github.com/PaulStoffregen/Time">Paul Stoffregen</a> for his Time Library. <br>
Ewald Kendziorra - www.kendziorra.nl for his NTP code that actually gives milliseconds!<br>
<a href="https://en.wikipedia.org/wiki/William_F._Baker_(television)">Dr. William F. Baker</a> for his inspiration for a high precision time piece. <br>

Schematic:

![schematicpic](https://cloud.githubusercontent.com/assets/26486146/25866851/d62eae5a-34c5-11e7-956d-2fb6067792cf.png)


Admin Page:

![](https://cloud.githubusercontent.com/assets/26486146/25913142/ae6f2eea-3587-11e7-8716-6e6c79ee2dcd.png)