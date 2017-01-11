Welcome to the busputer wiki!

# Configuring Arduino

following Libraries are needed to compile the Busbuter source.

- https://github.com/adafruit/Adafruit_FONA
- https://github.com/olikraus/u8glib/
- https://github.com/greiman/SdFat
- https://github.com/adafruit/Adafruit_SleepyDog



# Configuring Busputer

In the main file you can configure the features which you want.
At the moment following features are implemented:

- Display (EA DOGS102) which using u8g2 library (https://github.com/olikraus/u8glib/)
- SIM 808 (Fona 808 or LoNet 808) which using Adafruit Fona library (https://github.com/adafruit/Adafruit_FONA)
- SD Card which using SdFat library (https://github.com/greiman/SdFat)
- OneWire temperatur sensor
- Watchdog
- debugging options