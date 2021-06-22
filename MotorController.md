# Introduction
This library supports standard PWM motor controllers, but does not provide support for CAN-based motor controllers.  The driver class for motor controllers assumes the following things:
- a duty cycle of 25% (1/4 on, 3/4 off) is neutral, or no motion
- a duty cycle of 33% (1/3 on, 2/3 off) is full forward
- a duty cycle of 17% (1/6 on, 5/6 off) is full reverse

These are the same values used by most standard motor controllers, such as the old Victor 888s and 884s from previous FRC competition seasons, as well as many motor controllers used in hobbyist projects such as RC vehicles.  This library should also be able to drive Talon SRX and Victor SPX motor controllers in PWM mode, as well as REV Spark and Spark Max controllers, although these are all untested at this time.

This library also does not include any encoder, PID, or other more advanced features for motor controllers, although these may be added at a later date.

# Method Summary
## Header
`<MotorController.h>`

## Namespace
`namespace team967`

## Constructor
`MotorController(int pin, int channel, int frequency = DEFAULT_PWM_FREQUENCY, int resolution = DEFAULT_PWM_RES)`

Creates a new `MotorController` object using the specified arguments.  The pin is the pin number on the ESP32 to be used as the signal pin, and can be any GPIO pin that support PWM.  The channel is the PWM channel number to be used.  According to the ESP32 Technical Reference Manual, the ESP32 has 16 individual PWM channels, so you theoretically should be able to control 16 motors/servos simultaneously.  The frequency is the frequency of the PWM signal that will be sent to the controller, which defaults to 167 Hz (one cycle every 6 ms).  This default should be fine for most controllers, but you can change it if necessary.  The final field, resolution, specifies what resolution to use for the timing.  The ESP32 supports anything from 1 bit to 16 bit timing, but 8 and 16 are the two most common options.  The default for motors is 8 bit, as that is the resolution of the analog sticks on the PS3 controllers, so it makes for an easier translation.

## Methods
`void begin()`

Configures the pin specified in the constructor as an output and attaches it to the PWM channel specified in the constructor.  This method should be called after the constructor, but before any values are written to the controller.

`bool isInverted()`

Returns whether this motor controller has a software inversion.

`void set(int16_t power)`

Sets the motor controller output to `power`.  The limits on `power` depend on what resolution your controller is using, but in the event you pass a larger value than your resolution supports, it will automatically be reduced to the maximum power supported with the same direction.

`void setInverted(bool inverted)`

Sets the motor controller's inversion state to `inverted`.  Note that this inversion state is only in this software, if your motor controller's firmware supports inversion, this will not modify it, it will simply invert the output that the ESP32 sends to the controller, which may invert it again depending on the setting.


# Other resources
For some good example programs on using the `MotorController` class, please see the `ArcadeDrive` and `TankDrive` examples in the `examples` folder in this repository.