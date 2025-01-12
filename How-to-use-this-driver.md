This driver was implemented using the Arduino framework, but it should be easy to adapt for other frameworks:

* `nci::run(`) needs to be called in the superloop, or in its own thread in case you are using an OS
* you will need to adapt pn7160interface to use your platform's GPIO initialization and I2C routines
* you will need an alternative for the Arduino `millis()` routine. For stm32 this could be `HAL_GetTick()`


Note : the demo application is using the Teensy 3.2 board, which uses a dedicated I2C driver. Change the I2C library to (eg) Wire.h in case you are using another MCU/board.