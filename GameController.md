# Introduction
This class provides the ability to interface with a PlayStation 3 controller over Bluetooth to control the robot.  It allows access to the button states, analog stick positions, and battery level of the controller.

# Method Summary
## Header
`<GameController.h>`

## Namespace
`namespace team967`

## Constructor
`GameController(char *mac)`

Creates a new `GameController` object using `mac` as the ESP32's Bluetooth MAC address.  This needs to match the MAC that was written to the controller with the SixaxisPairTool.  Please note that only one Bluetooth connection can be active at a time, so while you can instantiate multiple instances of this class, you can only communicate with one controller at a time.

## Methods
`void begin()`

Starts Bluetooth with the MAC and becomes available to connect to with the controller.

`int8_t getRightStickX()`

Returns the value last read from the x-axis of the right analog stick.

`int8_t getRightStickY()`

Returns the value last read from the y-axis of the right analog stick.

`int8_t getLeftStickX()`

Returns the value last read from the x-axis of the left analog stick.

`int8_t getLeftStickY()`

Returns the value last read from the y-axis of the left analog stick.

`bool isButtonPressed(uint8_t button)`

Returns whether or not the specified button is pressed.  `#defines` for each of the buttons are contained in the header and are as follows:

`#define CROSS 0`

`#define SQUARE 1`

`#define TRIANGLE 2`

`#define CIRCLE 3`

`#define UP 4`

`#define DOWN 5`

`#define LEFT 6`

`#define RIGHT 7`

`#define LEFT_BUMP 8`

`#define RIGHT_BUMP 9`

`#define LEFT_TRIGGER 10`

`#define RIGHT_TRIGGER 11`

`#define LEFT_STICK 12`

`#define RIGHT_STICK 13`

`#define START 14`

`#define SELECT 15`

`#define PS 16`

Note that `LEFT_STICK` and `RIGHT_STICK` refer to the button that can be activated by pressing down on the analog stick, not whether the stick has moved.

`bool isConnected()`

Returns whether or not the ESP32 is still connected to the game controller.

`int getBattery`

Returns the current battery level of the controller.

# Other resources
For some good example programs on using the `GameController` class, please see the `ArcadeDrive` and `TankDrive` examples in the `examples` folder in this repository.