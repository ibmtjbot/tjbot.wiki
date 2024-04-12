## TJBot Body
TJBot's body can be built in one of three ways:

1. It can be 3D printed
2. It can be laser cut out of chipboard
3. You can design your own TJBot body however you like, using whatever materials you like!

If you would like to 3D print or laser cut TJBot's body (#1 and #2 above), we provide design files for these options! 🤖

### 3D Print
If you have access to a 3D printer, you can download these design files to print TJBot's body. If you don't have access to a 3D printer, there are a number of online 3D printing services you can use. Your local school or library may also provide access to a 3D printer.

The 3D print design files currently support Raspberry Pi models 3, 4, and 5, with a minor difference between one part used by RPi 3 and a different part used by RPi 4 and 5.

| Filename | Quantity | Description | 
| --- | --- | --- |
| 1 jaw - RPi 3.stl | 1 | Jaw piece for RPi 3 |
| 1 jaw - RPi 4.stl | 1 | Jaw piece for RPi 4 & 5 |
| 2 left leg - print w supports.stl | 1 | Left leg (print with supports) |
| 3 right leg - print w supports.stl | 1 | Right leg (print with supports) |
| 4 cross brace.stl | 1 | Cross brace |
| 5 left foot.stl | 1 | Left foot |
| 6 right foot.stl | 1 | Right foot |
| 7 bottom RPi retainer v2.stl | 1 | Bottom retainer |
| 8 camera sides - print two.stl | 2 | Camera side housing (optional) |
| 9 camera front.stl | 1 | Camera front housing (optional) |
| 10 camera back.stl | 1 | Camera back housing (optional) |
| 11 top RPi retainer.stl | 1 | Top retainer |
| 12 LED retainer.stl | 1 | LED retainer |
| 13 head.stl | 1 | Head |
| 14 arm.stl | 1 | Arm |

> 📦 Download the [3D print design files](images/TJBot3DPrintFiles.zip)

### Laser Cut
If you have access to a laser cutter, you can download andthese design files to cut out TJBot's body from a chipboard sheet. These design files require a chipboard dimension of 18" x 18".

The laser cut design files only support Raspberry Pi 3.

> 📦 Download the [laser cut design files](images/TJBotLasercutLines.zip)

## Electronics
There are a number of electronic components you can add to TJBot to bring him to life. Not all of these are required for all recipes.

### Raspberry Pi
The brain of TJBot is the Raspberry Pi, a small and inexpensive single-board computer. At a minimum, TJBot requires a Raspberry Pi 3 model B with a 16GB SD card. TJBot may also be powered by later generations of Raspberry Pi, such as the RPi 4 or RPi 5.

We recommend purchasing a Raspberry Pi kit that includes a power supply and memory card, such as the [Vilros Raspberry Pi 4 Complete Starter Kit](https://www.amazon.com/Vilros-Raspberry-Complete-Transparent-Cooled/dp/B07VFCB192).

> 🤖 It may be possible to make TJBot work on other models of Raspberry Pi, such as the Pi Zero 2W. If you accomplish this, [open an issue and let us know](../../issues)!

### LED
TJBot supports NeoPixel and Common Anode LEDs. TJBot supports a single LED mounted in it's head, although it is possible to connect multiple LEDs (or an LED striplight).

- [NeoPixel RGB LED (8mm)](https://www.adafruit.com/product/1734)
- [Chanzon 50 pcs 8mm RGB Multicolor LED Diode Lights Common Anode(Clear Round Transparent 3 Color)](https://www.amazon.com/Tricolor-Multicolor-Transparent-Electronics-Components/dp/B01CHZIXE0)

### Servo motor
TJBot uses a servo motor to wave its arm.

- [2PCS SG90 9g Servo Motor Micro Servo Metal Geared Motor Kit Mini Servos for RC Robot Helicopter Airplane Controls Car Boat with Cable (SG90)](https://www.amazon.com/Diitao-Geared-Helicopter-Airplane-Controls/dp/B0B885YW36)

### Jumper wires
Jumper wires are used to connect the LED and servo to the Raspberry Pi.

- [10cm 240pcs Breadboard Jumper Dupont Wires Cable Kit Male to Female, Male to Male, Female to Female Compatible with Arduino Projects and Raspberry Pi](https://www.amazon.com/dp/B0BTT31CBC/)

> 🤷‍♂️ Out of stock? Make sure you purchase both male-to-female and female-to-female wires, you will need both.

### Microphone
TJBot uses a small microphone to hear you speak.

- [2 Pcs USB 2.0 Mini Microphone, Laptop/Desktop PC Plug and Play for Skype, MSN, Yahoo Recording, YouTube, Google Voice Search and Games](https://www.amazon.com/KISEER-Microphone-Desktop-Recording-YouTube/dp/B071WH7FC6).

> 🤷‍♂️ Out of stock? Other brands of USB microphones will also work well with TJBot.

### Speaker
Although the Raspberry Pi has a 3.5mm audio jack, we recommend purchasing a USB audio adapter to avoid interference issues with the LED. We have also had limited success making Bluetooth speakers work reliably.

- [USB Audio Adapter - Works with Raspberry Pi](https://www.adafruit.com/product/1475)
- [Mini Speaker, Small Tiny Portable Bluetooth 5.0 Speakers Perfect for Outdoor Indoor(Black)](https://www.amazon.com/LEICEX-Bluetooth-Portable-Wireless-Speakers/dp/B0BPNYY61M)

> 🤷‍♂️ Out of stock? Any mini speaker with dimensions less than 1.75" x 1.75" x 1.75" will fit inside TJBot's body.

### Camera (optional)
If you would like to give TJBot the ability to see, you'll need a camera! This is an optional hardware accessory as none of the official recipes require a camera to function.

- [Raspberry Pi Camera Module V2-8 Megapixel,1080p (RPI-CAM-V2)](https://www.amazon.com/dp/B01ER2SKFS/)

> 📷 Note that either the 5MP or 8MP Raspberry Pi camera will work for TJBot.

## Assembly
Once you have obtained your TJBot body and electronics, please refer to the following instructions to see how to put it all together.

- Instructions to build the [3D-printed TJBot](https://www.instructables.com/Build-a-3D-Printed-TJBot/)
- Instructions to build the [laser cut TJBot](http://www.instructables.com/id/Build-TJ-Bot-Out-of-Cardboard/)

When connecting the LED and servo to the Raspberry Pi, please refer to this wiring diagram.

![](images/wiring.png)

TJBot expects LEDs and servos to be connected to specific kinds of pins, including voltage (+3.3v or +5v), ground, and data. See [https://pinout.xyz](https://pinout.xyz) for a complete pin diagram. The tables below show the default pins expected for different components, although these pin numbers can be overridden in TJBot's configuration.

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
