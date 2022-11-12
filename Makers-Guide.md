## Introduction

This guide gathers the required *software* and *hardware* components for your [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch).

## Required Hardware components

* [M5Stack Development Board Watch Kit](https://m5stack.com/collections/m5-accessory/products/development-board-watch-kit-excluding-core)

One of the following ESP32 Core variants:

* [M5Stack ESP32 Basic Core](https://m5stack.com/collections/m5-core/products/basic-core-iot-development-kit)
* [M5Stack ESP32 GREY](https://m5stack.com/collections/m5-core/products/grey-development-core?variant=16804796006490)
* [M5Stack M5Stack FIRE](https://m5stack.com/collections/m5-core/products/fire-iot-development-kit)

*Optional* RTC - Real Time Clock - unit:
* [M5Stack RTC Unit](https://shop.m5stack.com/collections/m5-sensor/products/real-time-clock-rtc-unit-hym8563)

*Optional* custom made RTC - Real Time Clock - extension unit based on the followings:
* [Adafruit DS3231 Precision RTC Breakout](https://www.adafruit.com/product/3013)
* [M5Stack 2.54mm Mini Proto Unit 70 Holes](https://m5stack.com/collections/m5-unit/products/mini-proto-board-unit)

Please refer to the [RTC unit](/kornel-schrenk/M5ezWatch/wiki/RTC-unit) assembly guide in order to build one.

## Required Software components

### Development IDE

* [Visual Studio Code](https://code.visualstudio.com/) 
* [PlatformIO IDE](https://platformio.org/)

### Arduino Libraries

* [M5Stack Library](https://github.com/m5stack/m5stack)
* [M5ez](https://github.com/ropg/M5ez)
* [M5ez Fork](https://github.com/kornel-schrenk/M5ez)
* [ezTime](https://github.com/ropg/ezTime)
* [M5Unit-RTC](https://github.com/m5stack/M5Unit-RTC)
* [RTClib](https://github.com/adafruit/RTClib)

### Software installation steps

1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Install [PlatformIO](https://platformio.org/) IDE Visual Studio Code extension
3. Install the [CP210X driver](https://docs.m5stack.com/#/en/arduino/arduino_development?id=usb-driver)
4. In PlatformIO **Home -> Platforms** install the **Espressif 32** platform
5. Install the required Arduino libraries in PlatformIO **Home -> Libraries**
6. If present remove the [TinyWireM](https://github.com/adafruit/TinyWireM) Arduino Library
7. Replace the [M5ez](https://github.com/ropg/M5ez) library with the [M5ez Fork](https://github.com/kornel-schrenk/M5ez) in the *<USER_HOME>/.platformio/lib* folder
8. Clone [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch)
9. In PlatformIO **Home -> Projects** open the **M5ezWatch** project
10. Connect the M5Stack Core / FIRE / GREY board to the computer
11. Build the **M5ezWatch** project
12. Upload the **M5ezWatch** project onto the connected M5Stack Core / FIRE / GREY board