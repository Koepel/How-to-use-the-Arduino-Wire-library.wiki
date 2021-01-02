# How to make a reliable I2C bus (hardware)

These things are important to remember:
* Keep a SDA wire away from a SCL wire. The I2C bus can not handle crosstalk between SDA and SCL.
* Different voltage levels of devices connected to the I2C bus can not be ignored.
* The I2C bus needs pullup resistors. Keep the sink current (to make the signal low) below 3 mA.
* OLED displays are known for disturbing the I2C bus for others.

***

There are many misconceptions about the I2C bus:
1. "_The I2C bus is open-drain so voltage levels have no influence_".  
The I2C bus is indeed open-drain. However, every processor and sensor has internal ESD protection diodes. A voltage at SDA and SCL that is too high will flow via those ESD diodes to VCC and might lift the voltage of the sensor and damage it.  

2. "_The I2C bus has two wires_".  
The I2C bus has three wires: SDA, SCL, GND.  
  
3. "_The I2C bus is a bus, so it can go through a cable_".  
The I2C bus was designed to be used on the same pcb board. The I2C bus is not meant to go through a cable. If wires or a short cable is used, then keep SDA away from SCL. The I2C bus can not handle crosstalk between SDA and SCL.  
  
4. "_The I2C bus is a bus, so it is ideal to communicate between two Arduino boards or between an Arduino board and a Raspberry Pi_".  
The I2C bus can be used to retrieve small packages of data from a sensor. When the I2C bus is used between two Arduino board (or with a Raspberry Pi) then the Arduino has to be set in Slave mode. That requires knowledge about writing clean code and how to use minimal code in interrupt routines. It is possible but there are a lot of bad examples. It is easier to use a Serial/UART communication between two Arduino boards. When a Raspberry Pi is used, then the Arduino can be connected to the USB bus and Serial communication over the USB bus can be used.  
  
5. "_My I2C bus works, so my pullup resistors are okay_".  
The maximum sink current for the standard I2C bus (100 kHz to 400 kHz) should not exceed 3mA. A small sink current on the other hand makes the bus weaker. It is best to calculate the sink current. I prefer a value between 1mA and 3mA.  
  
6. "_A level shifter will solve all problems with different voltage levels_".  
A level shifter is not ideal. Most of them use mosfets and make use of the internal diode of the mosfet. That makes the signals weaker. When two level shifters are used in the signal path, then it might no longer work.  
  
7. "_A Arduino Uno can sink 40 mA, so the I2C bus is much stronger_".  
A Arduino Uno can sink more than the minimal 3mA. Therefor a stronger I2C bus can be created with a low value of the pullup resistor. However, some manufacturers make sensors that can barely sink 3mA. To be compatible with those sensor, it is better to keep the I2C bus according to the I2C standard.
