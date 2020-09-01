<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/EPXGitHubLockup.png" style="float: left; margin-right: 10px;" />

The Expressive Pixels firmware has been designed so that it can be easily transposed to different microprocessor and toolchain platforms. 

<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/ArduinoLayers.png" style="float: left; height:100px; margin-right: 10px;" />


| Layer | Description |
| ------------- | ------------- |
| ExpressivePixelsCore | This layers contains the main application logic for connectivity, control & storage so the Expressive Pixels application, and communication protocol compatible software can control the device.  |
| ExpressivePixelsPlatform  | This layer contains the platform specific implementation of functionality for subsystems the Core layer is built upon, such as storage, Bluetooth, USB, and other hardware interfacing. |


