There are three common ways to check for bus errors.

## No check at all
In some cases it is no problem when there is no check at all for bus errors. For example if the sensor is soldered to the Arduino board. The Wire.read() will return -1 when there was no sensor. If that value of -1 causes no problem in the sketch, then no checking is needed.

## A single check
When the SDA and SCL wires are very short and the I2C bus is functioning good, then a single check for the sensor is often enough. It is possible to check if the sensor acknowledges to its I2C address. Some sensors have a special identifier byte, for example a WHO_AM_I identifier, that can be read.  
Once the sensor is detected, the rest of the code can run without error checking.

## Check everything
The Wire.endTransmission() returns an error code and the Wire.requestFrom() and Wire.available() return the number of received bytes. That can be checked every time a I2C bus transaction was done.  

It might seem that all this checking is a good thing, but it is trivial.  
When the I2C bus is so bad that errors might happen, it is doubtful that it will work at all. The Wire library can not handle I2C bus errors very well itself.  
I have seen no proof yet that all this extra checking is meaningful.