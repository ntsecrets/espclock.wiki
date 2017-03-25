![](https://cloud.githubusercontent.com/assets/26486146/24177219/60beea14-0e77-11e7-9600-91ca7fef7df3.png)

Welcome to the espclock wiki!


Here are some features:

* Full customization for time zones:  You can change the offset for Daylight savings or Std (or none at all) and when it starts and stops.
* Displays Hours, Minutes, Seconds, Tenths, Hundredths of seconds
* WPA2 Security
* Easy setup up: Press the setup button within 5 seconds of power-on to force into AP mode.  Connect to ESP-CLOCK-XXXXX and go to http://192.168.4.1 to configure Wifi settings
* Password protected: Unique to each ESP card, displayed on power on
* Frimware updates:  Can be updated by user remotely
* Fine adjust: Can tune clock by seconds
* Customization for NTP Server and sync interval (minimum of 60 seconds)
* Displays signal strength, last sync, first sync times
* Dim the display for night time
* Can run off of a standard USB Charger power supply


This clock uses the GPIO pins on the ESP8266-01 module to connect to 2 Adafruit 7 segment display backpacks.  A momentary ON switch is also used to put the clock into program mode.  A basic schematic includes a 3.3v regulator, the ESP8266, the two displays and the button.  The clock can use a 5v input such as a USB charger.


Schematic:

![schematic](https://cloud.githubusercontent.com/assets/26486146/24323873/a44b2bf2-1152-11e7-837a-2de77dcc0d78.png)


Admin Page:

![](https://cloud.githubusercontent.com/assets/26486146/24324106/7eabbf20-1156-11e7-8fe5-c844fc03c1ca.PNG)