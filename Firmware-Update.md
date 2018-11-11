The current firmware is available here: [Latest Firmware](https://github.com/ntsecrets/espclock/raw/master/esp8266-ledclock_v5/esp8266-ledclock_v5.ino.generic.bin)

To upload new firmware, enter in the browser IP followed by /fwupload
You can find the ip and password by pressing the rear button while the clock is operating.

For example:  http://192.168.1.7/fwupload

If prompted to login, the login is 'admin' and the password is the clock ID shown on startup / button press (all lower case).

Click Browse and find the .bin file you just downloaded.

Click Update, the clock display will freeze while it is uploading, and it will say Update Success when done. It will take about 30 seconds to reboot. When it is done your browser will go back to the upload button.  