Having difficulties making a TJBot recipe work? Please see these frequently asked questions.

# Testing your TJBot's hardware
As TJBot has a number of hardware components that may or may not be hooked up correctly, we provide an additional set of hardware tests. These tests are contained in the `tests` directory and may be run via `npm run-script`. See the [instructions for running the hardware tests](tests/README.md) for more detail.

# How to debug TJBot
TJBot uses the `winston` library to log information about its internal operation. You can adjust the log level through the `log.level` configuration parameter as follows:

    const tj = new TJBot({
        log: {
            level: 'verbose'
        }
    });

`winston` defines an number of logging levels, but in general the ones used by TJBot are `info` (lowest detail), `verbose` (more detail), and `silly` (highest level of detail).

If you have an issue with TJBot, try increasing the log level first to see more detail as to what could be going on.

# LED Issues

## LED doesn't light up
If the LED does not light up, you can try moving the power from 3.3 to 5 volts. If neither the 3.3v or 5v pins work, you will need a 1N4001 diode. The diode is inserted between the power pin of the LED (the shorter of the two middle pins) and the 5v pin on the Raspberry Pi.

## LED shows the wrong color
By default, TJBot sends colors to the LED in "RGB" format. Some LEDs may expect colors to be sent in the "GRB" format. The configuration option `shine.grbFormat` lets you switch between these two formats.

    const tj = new TJBot({
        shine: {
            grbFormat: true
        }
    });

## LED still shows the wrong color, rapidly flashes different colors, or flashes when audio is playing
If the LED shows the wrong color, rapidly flashes different colors, or flashes when audio is playing, it may be due to interference with the built-in audio hardware. Depending on your configuration of Raspbian, the sound drivers may be more aggressive in taking away control of GPIO 18 from other processes. If your LED shows random colors instead of the expected color, use this trick to fix it.

    $ sudo cp bootstrap/tjbot-blacklist-snd.conf /etc/modprobe.d/
    $ sudo update-initramfs -u
    $ sudo reboot

After TJBot finishes rebooting, confirm no "snd" modules are running.

    $ lsmod

## LED doesn't work on Raspberry Pi 4
There is a known issue in the `rpi-ws281x-native` library on Raspberry Pi 4 that prevents the LED from shining and you may see the following error:

    error initializing - 3 Hardware revision is not supported
    Verbose: shining my LED to RGB color 0xFF0000
    Segmentation Fault

There is a software workaround which involves checking out code from a special branch. As of this writing, this branch has not been merged into the main `rpi-ws281x-native` library. Within the `tjbot/recipes/speech_to_text` directory, run the following commands:

    $ npm install rpi-ws281x-native@latest
    $ git clone --single-branch --branch raspi4support https://github.com/jimbotel/rpi_ws281x.git
    $ cp -r rpi_ws281x/* node_modules/rpi-ws281x-native/src/rpi_ws281x
    $ npm build node_modules/rpi-ws281x-native

If that solution doesn't work you can also try:
    
    $ git clone https://github.com/jgarff/rpi_ws281x.git
    $ rm -rf /var/app/node_modules/rpi-ws281x-native/src/rpi_ws281x
    $ cp -r rpi_ws281x /var/app/node_modules/rpi-ws281x-native/src
    $ cd /var/app/node_modules/rpi-ws281x-native
    $ sudo node-gyp rebuild
    
## I'm still having troubles with the LED!
If you have additional difficulties not covered in this guide, please refer to [Adafruit's NeoPixel on Raspbeery Pi guide](https://learn.adafruit.com/neopixels-on-raspberry-pi/overview) to troubleshoot.

# Audio issues

## My Bluetooth speaker doesn't play audio
Many people have reported numerous issues regarding Bluetooth speakers and TJBot. We **do not** recomend using a Bluetooth speaker with TJBot, as we have never reliably been able to make it work. In some instances, audio works over Bluetooth but when TJBot speaks, the speech is clipped (e.g. the first word is dropped) or garbled. In other instances, audio fails to work at all over Bluetooth, even when it works outside of TJBot (e.g. with ALSA's `aplay` command). Therefore, we recommend using a [USB audio adapter](https://www.adafruit.com/product/1475) and connecting a speaker to its 3.5mm audio jack.

## TJBot isn't listening to what I'm saying ~or~ TJbot isn't speaking!
TJBot uses the ALSA sound system for it's audio needs -- recording from the microphone and playing sound to a speaker. Under the hood, TJBot uses `arecord` for sound recording and `aplay` for sound playback. In most cases, audio with TJBot should "just work." However, take a look at the following guidance if you do encounter difficulties.

### Using a USB sound card?
If you are using a USB sound card, you may need to disable the internal 3.5mm audio jack. Disabling the interal audio jack is recommended on Raspberry Pi 3 since it conflicts with the LED from working properly. If you didn't do this step when bootstrapping your TJBot, you can do it manually by running the following command from your `tjbot` directory:

    $ cd bootstrap
    $ sudo cp tjbot-blacklist-snd.conf /etc/modprobe.d/

Next, reboot your Raspberry Pi.

    $ sudo reboot

If your audio still doesn't work, it may be necessary to explictly specify the recording and playback devices in your `tjbot.toml` file.

#### Look up your speaker device
You can use the `aplay -l` command to look up your speaker device. Here is an example using a USB soundcard:

    $ aplay -l
    **** List of PLAYBACK Hardware Devices ****
    card 0: Device [USB PnP Sound Device], device 0: USB Audio [USB Audio]
      Subdevices: 1/1
      Subdevice #0: subdevice #0
    card 2: vc4hdmi [vc4-hdmi], device 0: MAI PCM i2s-hifi-0 [MAI PCM i2s-hifi-0]
      Subdevices: 1/1
      Subdevice #0: subdevice #0

In this example, our USB soundcard is identified as "USB PnP Sound Device." It is attached to "card 0" as "device 0". In your `tjbot.toml` configuration file, you can explicitly specify this device as:

    [Speak]
    device = 'plughw:0,0' # corresponds to "card 0, device 0"

> 💡 We recommend using the device identifier of "plughw" over "hw" as "plughw" tells ALSA to perform transparent sample format and sample rate conversions. More details can be found [in this article](https://owntone.github.io/owntone-server/advanced/outputs-alsa/).

#### Look up your microphone device
You can use the `arecord -l` command to look up your microphone device. Here is an example:

    $ arecord -l
    **** List of CAPTURE Hardware Devices ****
    card 0: Device [USB PnP Sound Device], device 0: USB Audio [USB Audio]
      Subdevices: 1/1
      Subdevice #0: subdevice #0
    card 1: Device_1 [USB PnP Sound Device], device 0: USB Audio [USB Audio]
      Subdevices: 1/1
      Subdevice #0: subdevice #0

In this example, the "USB PnP Sound Device" is listed twice. Since we observed that "card 0" is actually being used for playback (see the output of `aplay -l` above), we conclude that "card 1" is the device for our microphone. In your `tjbot.toml` configuration file, you can explicitly specify this device as:

    [Listen]
    device = 'plughw:1,0' # corresponds to "card 1, device 0"

#### My device identifiers change every time I reboot my Raspberry Pi!
Device identifiers may change each time you reboot your Raspberry Pi. [These instructions](https://gist.github.com/rnagarajanmca/63badce0fe0e2ad126041c7c139970ea#configure-usb-audio-device-as-default-device) explain how to manually force your USB soundcard to be the default audio device.

We provide a configuration file in `bootstrap/alsa-base.conf` that forces your USB sound card to become the default audio device. Copy this file to `/etc/modprobe.d/` and reboot your Pi.

    $ sudo cp bootstrap/alsa-base.conf /etc/modprobe.d/
    $ sudo reboot

Each time you reboot your Pi, the device identifiers should now be the same. If not, please [open an issue](../issues) and let us know!

## TJBot's speaker volume is too low
Since TJBot uses the ALSA sound system for playing back audio, you can run `alsamixer` to control the output volume of your speaker.

    $ alsamixer

Use the up and down arrows to adjust the volume. Press the escape key when you are finished to save the new volume and exit.

# Servo issues

## TJBot's arm is waving backwards or upside-down
Different models of servo may use different "stop points" to set the position of the servo. The TJBot library uses a set of stop points that work with the [RioRand SG90 9G servo](https://www.amazon.com/RioRand-micro-Helicopter-Airplane-Controls/dp/B00JJZXRR0). If these stop points don't work for your servo, try experimentally redefining the stop points defined in `TJBot.SERVO`:

    TJBot.SERVO.ARM_BACK = <your stop point> // default: 500
    TJBot.SERVO.ARM_UP = <your stop point> // default: 1400
    TJBot.SERVO.ARM_DOWN = <your stop point> // default: 2300
