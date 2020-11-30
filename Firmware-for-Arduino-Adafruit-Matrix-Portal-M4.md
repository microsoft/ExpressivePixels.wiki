<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/EPXGitHubLockup.png" style="float: left; margin-right: 10px;" />

The Expressive Pixels firmware for Arduino will run full featured on the Adafruit Matrix Portal M4 board, supporting connectivity and control from the Expressive Pixels authoring application.

Some of the features supported:

* Live! rendering of animations and authoring from the Expressive Pixels application.
* Upload and storage of animations on the Matrix Portal M4 flash chip
* Auto-play of stored animations upon boot
* Animation triggering from GPIO pins A1, A2, A3, A4

## How to build the firmware using the Arduino IDE

* Install the latest Arduino IDE
* Ensure you have the Adafruit Matrix Portal M4 (SAMD51) board selected (you will need to ensure you add this board)

* Install the latest [Expressive Pixels Arduino Core Library](https://github.com/microsoft/ExpressivePixels/blob/master/Firmware/Arduino/ExpressivePixelsArduinoCoreLibrary.zip)
* Install the latest [Expressive Pixels Arduino Platform Library](https://github.com/microsoft/ExpressivePixels/blob/master/Firmware/Arduino/ExpressivePixelsArduinoPlatformLibrary.zip)
* Install the latest [Adafruit SPI Flash Library](https://github.com/adafruit/Adafruit_SPIFlash)
* Install the latest [Adafruit SDFat Library](https://github.com/adafruit/SdFat)
* Install the latest [Adafruit Bus IO Library](https://github.com/adafruit/Adafruit_BusIO)
* Install the latest [Adafruit Protomatter Display Library](https://github.com/adafruit/Adafruit_Protomatter)
* Install the latest [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)
* Install the latest [Adafruit DotStar Library](https://github.com/adafruit/Adafruit_DotStar)
* Install the latest [Adafruit Neopixel library](https://github.com/adafruit/Adafruit_NeoPixel)

* Within the Arduino IDE open the [ExpressivePixelsFull.ino](https://github.com/microsoft/ExpressivePixels/blob/master/Firmware/Arduino/Examples/ExpressivePixelsFull/ExpressivePixelsFull.ino) project
* Ensure TinyUSB is selected as the USB Stack
<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/ArduinoTinyUSB.png" style="float: left" />
* Build!!
* Upload!!

## How to use the Matrix Portal M4 with the Expressive Pixels application




