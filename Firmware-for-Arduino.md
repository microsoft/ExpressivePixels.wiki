<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/EPXGitHubLockup.png" style="float: left; margin-right: 10px;" />

The Expressive Pixels firmware has been designed so that it can be easily transposed to different microprocessor and toolchain platforms. 

<p align="center">
<img src="https://github.com/microsoft/ExpressivePixels/blob/master/images/ArduinoLayers.png" height="300" style="float: left; margin-right: 10px;" />
</p>

| Layer | Description |
| ------------- | ------------- |
| ExpressivePixelsCore | This layers contains the main application logic for connectivity, control & storage so the Expressive Pixels application, and communication protocol compatible software can control the device.  |
| Minimal | The Minimal implementation contains just the necessary classes to render animations using the binary format that is exported from the Expressive Pixels authoring app.  |
| ExpressivePixelsPlatform  | This layer contains the platform specific implementation of functionality for subsystems the Core layer is built upon, such as storage, Bluetooth, USB, and other hardware interfacing. |



## Creating a new Platform implementation
