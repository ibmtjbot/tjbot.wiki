## 3D Print and Laser Cut
You can make your own TJBot 3D print or laser cut by downloading the design files and printing them yourself. You can also purchase a 3D print or laser cut cardboard from a third party.

**3D Print**
- Download the [TJBot 3D design file](images/TJBot3DPrintFiles.zip)
- Purchase from third party like [Shapeways](https://www.shapeways.com/upload-3d-print-files-models)

**Laser Cut**
- Download the [TJBot laser cut design file](images/TJBotLaserCutLines.zip)
- Purchase a laser cut carboard print from a third party like [Texas Laser Creations](http://texlaser.com).

> 💡 The current designs are only for the Raspberry Pi 3 models. We are in the process of updating the design files to be compatible with the newer Raspberry Pis, check back soon!

## Electronics
There are a number of components you can add to TJBot to bring him to life. Not all of these are required for all recipes.

> 💡 TJBot only works with Raspberry Pi and is optimized for the Raspberry Pi 3 models. We are work hard on optimizing TJBot for the newer Raspberry Pi models, check back soon!

- [Raspberry Pi 3 + SD card preloaded with NOOBS](https://www.amazon.com/Vilros-Raspberry-Complete-Starter-Clear/dp/B01CUMNIV8/). **This is a required component to make TJBot work!** 🤖
- LED. We recommend the [NeoPixel RGB LED (8mm)](https://www.adafruit.com/product/1734), although TJBot supports Common Anode LEDs as well. Note that if you are not using a NeoPixel LED, you may also need to add resistors between it and the Raspberry Pi. Neopixel LEDs do not require resistors.
- [Female-to-male and Female-to-female jumper wires](https://www.amazon.com/dp/B0BTT31CBC/ref=syn_sd_onsite_desktop_0?ie=UTF8&pd_rd_plhdr=t&th=1). TJBot will only need 3 of each of these tyupe of wires, so you’ll have extra.
- [USB Microphone](https://www.amazon.com/Wendry-Portable-Microphone-Recording-Computer/dp/B07SVYVZ1H). Other brands of USB microphones should also work.
- Mini Speaker. We recommend any small speaker with the ability to connect to a 3.5mm audio jack. You can also use a [Mini Bluetooth Speaker](https://www.amazon.com/LEICEX-Bluetooth-Portable-Wireless-Speakers/dp/B0BPNYY61M), with dimensions <= 1 and 3/4 inch cube to fit in the TJBot. 
> 💡 For the best audio experience, we recommend using a [USB Audio Adapter](https://www.adafruit.com/product/1475) to avoid audio interference with the LED and to avoid difficulties in making Bluetooth speakers work reliably.
- [Servo Motor](https://www.amazon.com/Diitao-Geared-Helicopter-Airplane-Controls/dp/B0B885YW36). Note that the red (middle) wire is 5v, the brown wire is ground, and the orange wire is data.
- [Raspberry Pi Camera](https://www.amazon.com/dp/B01ER2SKFS/). Either the 5MP or 8MP camera will work.

## Assembly
Once you have obtained your TJBot card board cutout, please refer to the following assembly instructions to put it all together.
- [Cardboard Cutout](http://www.instructables.com/id/Build-TJ-Bot-Out-of-Cardboard/)
- [3D Print](https://www.instructables.com/Build-a-3D-Printed-TJBot/)

For reference, here is the wiring diagram to hook up a Neopixel LED and servo to your Raspberry Pi.

![](images/wiring.png)

TJBot expects LEDs and servos to be connected to specific kinds of pins, including voltage (+3.3v or +5v), ground, and data. See [https://pinout.xyz](https://pinout.xyz) for a complete pin diagram. The tables below shows the default pins expected for different components, although these pin numbers can be overridden in TJBot's configuration.

### Neopixel LED

| PIN type | PIN Name | Physical PIN |
|---|---|---|
| Data | GPIO 18 | Physical 12 |
| Power | +3.3v | Physical 1 |
| Ground | Ground | Physical 6 |

> 💡 Be careful when connecting the LED! If it is connected the wrong way, you may end up burning it out. The Neopixel LED has a flat notch on one side; use this to orient the LED and figure out which pin is which.

### Common Anode LED

| PIN type | PIN Name | Physical PIN |
|---|---|---|
| Red | GPIO 19 | Physical 35 |
| Power | +3.3v | Physical 17 |
| Green | GPIO 13 | Physical 33 |
| Blue | GPIO 12 | Physical 32 |

> 💡 Common Anode LEDs and Neopixel LEDs can both be connected to TJBot at the same time and will shine the same color. However, TJBot's head only has room for one LED!

### Servo

| PIN type | PIN Name | Physical PIN |
|---|---|---|
| Data (orange) | GPIO 7 | Physical 26 |
| Power (red) | +5v | Physical 2 |
| Ground (brown) | Ground | Physical 14 |