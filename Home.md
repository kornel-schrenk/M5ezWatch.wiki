[[/images/HomeScreenNotifications.png|]]

## Motivation

The [M5Stack ESP32 Basic Core](https://m5stack.com/collections/m5-core/products/basic-core-iot-development-kit) device is a compact little device. I bought one, because it seemed to me the right platform for my hardware projects. I also noticed that there is a [M5Stack Development Board Watch Kit](https://m5stack.com/collections/m5-accessory/products/development-board-watch-kit-excluding-core), which makes the platform portable. I wanted to install the first obvious application to this device: a simple watch. Unfortunately the product [documentation](https://docs.m5stack.com/#/en/accessory/watch) page only mention **smart watch** as a possible application, but there is no link to a real program. The idea popped into my mind: Am I able to write one? The result can be found in the [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) GitHub repository.

## Dependencies

M5ezWatch is based on the [M5ez](https://github.com/ropg/M5ez) library. It provides a really good basis for M5Stack Core based development projects. During the [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) project development I had to add some changes to the original library. The result can be found in my [fork](https://github.com/kornel-schrenk/M5ez). I plan to contribute these back to the original project.

The [M5ez](https://github.com/ropg/M5ez) library depends on [ezTime](https://github.com/ropg/ezTime). It was used to handle all time related functionalities in the project, except the ability to keep the current time between device restarts. For that purpose I build a new [RTC unit]() and used the [RTClib](https://github.com/adafruit/RTClib) library from [Adafruit](https://www.adafruit.com/).

The [RTC unit]() is optional, but a very handy extension. It helps to keep the time between device turn off and on thans to its built in battery. If it is not used, after a restart [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) has to connect to the Wifi and the **Update** button has to be used to retrieve the current time.

## Links

* [Quick Start Guide](/kornel-schrenk/M5ezWatch/wiki/Quick-Start-Guide)
* [Users Guide](/kornel-schrenk/M5ezWatch/wiki/Users-Guide)
* [Makers Guide](/kornel-schrenk/M5ezWatch/wiki/Makers-Guide)
* [RTC unit](/kornel-schrenk/M5ezWatch/wiki/RTC-unit) assembly