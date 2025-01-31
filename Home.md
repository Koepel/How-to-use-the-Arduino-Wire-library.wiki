The Arduino Wire library is used for I2C communication. These pages will explain how to use it:

* [Common mistakes](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Common-mistakes)
* [Explanation of the functions of the Wire library](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Explanation-of-the-functions-of-the-Wire-library)
* [Check for bus errors ?](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Check-for-bus-errors-%3F)
* [Adding a checksum (is almost useless)](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Adding-a-checksum-(is-almost-useless))
* [Buffer size of the Wire library](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Buffer-size-of-the-Wire-library)
* [Arduino in Target mode](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Arduino-in-Target-mode)
* [Tricks that are (almost) allowed](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Tricks-that-are-(almost)-allowed)

***

Hardware related:

* [How to make a reliable I2C bus](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/How-to-make-a-reliable-I2C-bus).
* [How to unlock a stuck I2C bus](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/How-to-unlock-a-stuck-I2C-bus).
* [A I2C bus between two Arduino boards in a project with motors.](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/A-I2C-bus-between-two-Arduino-boards-in-a-project-with-motors.)

***

Nick Gammon wrote an excellent tutorial about I2C and the Arduino Wire library: [www.gammon.com.au/i2c](http://www.gammon.com.au/i2c)

***

The I2C bus was created by Philips and that part of the company became NXP. In 2021 NXP changed the names for I2C devices to "Controller" and "Target". The "Controller" controls the I2C bus and generates the clock signal. The "Target" is for example a sensor.
