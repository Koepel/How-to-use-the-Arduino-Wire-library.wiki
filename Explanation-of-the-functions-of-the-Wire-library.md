## Initialize

The function **Wire.begin()** starts the hardware and software.

What about a delay after a Wire.begin() ?  
A delay after Wire.begin() is probaby not needed. There are often external pullup resistors that keep the SDA and SCL signals high. Even without external pullup resistors there is probably no delay needed. The I2C devices will recognize the first START condition.

Note: 
  It is possible (but very rare) that when the Arduino board intensively uses the I2C bus and also resets a lot, that a I2C device could be in a erroneous state and causes the I2C bus to be stuck. In some situations it might be possible to [unlock a stuck I2C bus](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/How-to-unlock-a-stuck-I2C-bus) before calling Wire.begin().

| Function  | Parameters | Return value | notes |
| ------------- | ------------- | ------------- | ------------- |
| Wire.begin() | 1. The own I2C Target address. | - | The parameter is only used when the Arduino is set in Target mode. Some boards also set the pins for SDA and SCL. |

***

## Write data

The functions **Wire.beginTransmission()**, **Wire.write()**, **Wire.endTransmission()** are used to write data.
These three functions work together.  
The Wire.beginTransmission() and Wire.endTransmission() should never be used on their own.  
To test if a sensor will acknowledge to its address, a Wire.write() in the middle is not needed.  
The maximum number of bytes that can be written depends on the buffer size (inside the Wire library).  
Read more about the buffer size: [Buffer size of the Wire library](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Buffer-size-of-the-Wire-library).

| Function  | Parameters | Return value | notes |
| ------------- | ------------- | ------------- | ------------- |
| Wire.beginTransmission() | 1. The I2C address. | - | - |
| Wire.write() | 1. A byte or a zero-terminated string or a pointer. <br>2. The number of bytes when the first parameter is a pointer. | - | The return value should tell if the data fits in the buffer, but sometimes that number is not reliable due to a bug. There is no need to use the return value. If the buffer size is unknown, then Wire.availableForWrite() tells how large the buffer is. |
| Wire.endTransmission() | 1. false for a repeated start. | An error code, 0 is no error. | The parameter is for the STOP condition. When the parameter is false then there is no STOP and the next START will be a repeated start. |

***

## Read data
The function **Wire.requestFrom()** reads data.
After it is finished, the received data is in a buffer (inside the Wire library). That data can be read with **Wire.read()**. The **Wire.available()** tells how many bytes are still in that buffer.

When there was a problem during the I2C bus activity, the received bytes up to that point are not reliable. With the Arduino Wire library it is not even possible to know if there are any reliable bytes before the bus error did happen. It is therefor better to first check for errors and if there are no errors, then read all the bytes.  
Checking for errors might not be needed, see the [Check for bus errors ?](https://github.com/Koepel/How-to-use-the-Arduino-Wire-library/wiki/Check-for-bus-errors-%3F) page.

| Function  | Parameters | Return value | notes |
| ------------- | ------------- | ------------- | ------------- |
| Wire.requestFrom() | 1. The I2C address <br>2. The number of requested bytes. | The number of received bytes. | There is a third parameter, but that is not used. |
| Wire.available() | - | The number of bytes that are still in a buffer. | - |
| Wire.read() | - | 8-bit data as part of a integer. | The integer makes it possible to return -1 when there was no data |
