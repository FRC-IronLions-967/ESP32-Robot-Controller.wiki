# Introduction
From a functional perspective, the only difference between the `PWMServo` class and the `MotorController` class is that the servo deals in position and the motor controller deals in speed.  If you want to run a servo in continuous mode, a `MotorController` object should provide the desired functionality.

# Method Summary
## Header
`<PWMServo.h>`

## Namespace
`namespace team967`

## Constructor
`PWMServo(int pin, int channel, int frequency = DEFAULT_PWM_FREQUENCY, int resolution = DEFAULT_PWM_RES)`

Creates a new `PWMServo` object using the specified arguments.  The pin is the pin number on the ESP32 to be used as the signal pin, and can be any GPIO pin that support PWM.  The channel is the PWM channel number to be used.  According to the ESP32 Technical Reference Manual, the ESP32 has 16 individual PWM channels, so you theoretically should be able to control 16 motors/servos simultaneously.  The frequency is the frequency of the PWM signal that will be sent to the servo, which defaults to 167 Hz (one cycle every 6 ms).  This default should be fine for most servos, but you can change it if necessary.  The final field, resolution, specifies what resolution to use for the timing.  The ESP32 supports anything from 1 bit to 16 bit timing, but 8 and 16 are the two most common options.  The default for servos is 16 bit, which provides the greatest accuracy when trying to command an angle.

## Methods
`void begin()`

Configures the pin specified in the constructor as an output and attaches it to the PWM channel specified in the constructor.  This method should be called after the constructor, but before any values are written to the servo.

`bool isInverted()`

Returns whether this servo has a software inversion.

`void setAngleDegrees(int8_t angle)`

Commands the servo to move to an angle of `angle`.  Valid angles are anywhere from -90 to 90 degrees, with 0 degrees being the servo's default position.  As of this writing, these limits are not modifiable, but may be made modifiable in the future.

`void setInverted(bool inverted)`

Sets the servo's inversion state to `inverted`.  Similar to the `MotorController` class, this only inverts the output sent to the controller.

# Other resources
For some good example programs on using the `PWMServo` class, please see the `Servo` example in the `examples` folder in this repository.