[[/images/M5ezWatch.png|]]

## Motivation

The [M5Stack ESP32 Basic Core](https://m5stack.com/collections/m5-core/products/basic-core-iot-development-kit) is a compact little device. I bought one, because it seemed to me the right platform for my hardware projects. I also noticed that there is a [M5Stack Development Board Watch Kit](https://m5stack.com/collections/m5-accessory/products/development-board-watch-kit-excluding-core), which makes the platform portable. I wanted to install the first obvious application onto this device: a simple watch. Unfortunately the product [documentation](https://docs.m5stack.com/#/en/accessory/watch) page only mentions **smart watch** as a possible application, but there is no link to a real program. Then an idea popped into my mind: Am I able to write one? The result can be found here in the [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) GitHub repository.

## Dependencies

M5ezWatch is based on the [M5ez](https://github.com/ropg/M5ez) library. It provides a really good basis for M5Stack Core related development projects. During [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) development I had to add some changes to the original library. The result can be found in my [fork](https://github.com/kornel-schrenk/M5ez). I plan to contribute these back to the original repository.

[M5ez](https://github.com/ropg/M5ez) library depends on [ezTime](https://github.com/ropg/ezTime). It was used to handle all time related functionalities in this project, except the ability to keep the current time between device restarts. For that purpose I used the official [M5Stack RTC Unit](https://shop.m5stack.com/collections/m5-sensor/products/real-time-clock-rtc-unit-hym8563), which is the replacement of the former custom made [RTC unit](/kornel-schrenk/M5ezWatch/wiki/RTC-unit). 

## Optional RTC unit

The [M5Stack RTC Unit](https://shop.m5stack.com/collections/m5-sensor/products/real-time-clock-rtc-unit-hym8563) module is optional, but a very handy extension. It helps to keep the time between device turn off and on thanks to its built in battery. If it is not used, after a restart [M5ezWatch](https://github.com/kornel-schrenk/M5ezWatch) has to connect to the Wifi. The current time can be retrieved with the **Update** button.

## Links

* [Quick Start Guide](/kornel-schrenk/M5ezWatch/wiki/Quick-Start-Guide)
* [Users Guide](/kornel-schrenk/M5ezWatch/wiki/Users-Guide)
* [Makers Guide](/kornel-schrenk/M5ezWatch/wiki/Makers-Guide)
* Custom made [RTC unit](/kornel-schrenk/M5ezWatch/wiki/RTC-unit) assembly