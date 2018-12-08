Welcome to the drv2605 wiki!

This i2c driver was written for the Adafruit DRV2605 board. It can be modified to work with the Sparkfun board.

If you unsure if you have a good motor, test the motor on 3 volt rails first to see if it vibrates.
If the I2C device still isn't moving the motor, hookup an led to see if it is pulsing. If the LED works, the motor is incorrect ie drawing to much current or the chipset is not providing enough voltage to power the motor. Faint LED pulses may indicate not enough voltage being supplied to the motor. The DRIVE time in Control 1 register may need adjusting. If the bit is set too low, it can affect the actuator startup time. If it is set too high, it can cause instability.