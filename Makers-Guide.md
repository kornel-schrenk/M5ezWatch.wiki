# Introduction

This guide is about how to make your own M5ezWatch.

# Required Hardware components


# Required Software components

## Development IDE

* [Visual Studio Code](https://code.visualstudio.com/) 
* [PlatformIO](https://platformio.org/)

## Arduino Libraries

* [M5Stack Library](https://github.com/m5stack/m5stack)
* [M5ez](https://github.com/ropg/M5ez)
* [M5ez Fork](https://github.com/kornel-schrenk/M5ez)
* [ezTime](https://github.com/ropg/ezTime)
* [RTClib](https://github.com/adafruit/RTClib)

# Software installation steps

1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Install [PlatformIO](https://platformio.org/) IDE Visual Studio Code extension
3. Install the [CP210X driver](https://docs.m5stack.com/#/en/arduino/arduino_development?id=usb-driver)
4. In PlatformIO **Home -> Platforms** install the **Espressif 32** platform
5. Install the required Arduino libraries in PlatformIO **Home -> Libraries**
6. If present remove the [TinyWireM](https://github.com/adafruit/TinyWireM) Arduino Library
7. Replace the [M5ez](https://github.com/ropg/M5ez) library with the [M5ez Fork](https://github.com/kornel-schrenk/M5ez) in the <USER_HOME>/.platformio/lib folder
8. Clone [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch)
9. In PlatformIO **Home -> Projects** open the **M5ezWatch** project
10. Connect your M5Stack Core / FIRE / GREY board to your computer
11. Build the **M5ezWatch** project
12. Upload the **M5ezWatch** project to your M5Stack Core / FIRE / GREY board