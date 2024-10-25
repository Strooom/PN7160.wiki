This driver was implemented using the Arduino framework, but it should be easy to adapt for other frameworks:

* `nci::run(`) needs to be called in the superloop, or in its own thread in case you are using an OS
* you will need to adapt pn7160interface to use your platform's I2C routines
* you will need an implementation for the Arduino `millis()` routine.