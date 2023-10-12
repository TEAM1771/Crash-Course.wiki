Getting data from driver controllers is essential for controlling robots. 

# frc::Joystick

The joystick class refers to any type of controller/joystick and can be included as follows:

```
#include <frc/Joystick.h>
```

Initialize Joystick:
Declare a joystick object to interface with your driver station's game controller.

```
frc::Joystick ps5{0};  // Replace '0' with the USB port number of your controller which can be found in DriverStation
```

## Accessing Joystick values

Getting data directly from the joysticks is very simple.

```
frc::Joystick ps5{0};

double x_joy = ps5.GetX(); // Refers to the left/right of left joystick on the ps5 controler
double y_joy = -ps5.GetY(); // Refers to the up/down of left joystick on the ps5 controller
// We invert the y value because we want down to be -1 and up to be 1 (wpilib gives the opposite)
```

# Buttons
To access button states, you can use the GetRawButton method on the joystick object. For example, to check if button 1 (A button on an Xbox controller) is pressed, you can use:

```
bool is_button_pressed = driverController.GetRawButton(1);
```

Respond to Button Press:
You can use the button states to trigger actions in your robot code. For example, to control a motor when button 1 is pressed, you might do something like this in your robot's TeleopPeriodic method:

```
if (driverController.GetRawButton(1)) 
{
    // Perform an action, e.g., start a motor
} else 
{
    // Stop the motor
}
```

## Buttons as variables

To instead refer to buttons are variables (reduces repeated code), we have written a simple "JoystickButton" wrapper class.

```
class JoystickButton
{
    frc::GenericHID &stick_;
    int const button_;

public:
    JoystickButton(frc::GenericHID &, int button);
    [[nodiscard]] operator bool() const { return stick_.GetRawButton(button_); }

    [[nodiscard]] bool isButtonPressed() const;
    bool hasButtonBeenPressed();
    bool hasButtonBeenReleased();
};
```

To initialize a button:
```
frc::Joystick ps5{0};

JoystickButton triangle{ps5, 4};
```

Now, in a function like TeleopPeriodic(), you can directly refer to this button.

```
if(triangle.isButtonPressed())
{
    // Run a motor
}
else
{
    // Stop
}
```


## Button Mapping:
Make sure you understand the button mapping of your specific controller. The button numbers (1, 2, 3, etc.) correspond to the physical buttons on your controller and may vary depending on the controller type.

This can be easily represented in code using an enum:
```
enum PS5BUTTONS
{
    LEFT_BUMPER = 5,
    RIGHT_BUMPER = 6,
    LEFT_TRIGGER = 7,
    RIGHT_TRIGGER = 8,
    TRIANGLE = 4,
    CIRCLE = 3,
    SQUARE = 1,
    X = 2,
    SHARE = 9,
    OPTIONS = 10,
    LEFT_JOYSTICK = 11,
    RIGHT_JOYSTICK = 12
};

inline JoystickButton triangle{ps5, TRIANGLE};
```

# Extra Resources
Refer to the [WPILib documentation](https://docs.wpilib.org/en/stable/docs/software/basic-programming/joystick.html) for more in-depth information and examples.