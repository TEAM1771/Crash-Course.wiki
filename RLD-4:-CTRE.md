# The CTRE Library
Cross The Road Electronics is a FRC vendor that manufactures encoders (sensors), motors, motor controllers, and more. The CTRE library, nicknamed Phoenix (version 6) allows us to communicate with and control all their products in robot code.

## Installing the library

To install the library, refer to CTRE's [guide](https://pro.docs.ctr-electronics.com/en/latest/docs/installation/installation.html#online) to online installation.

To use the library in code, you still need one more step. In each file you use it, type
`#include <ctre/phoenix6>`

## TalonFX (controls Falcon motors)

**TalonFX** refers to the integrated motor controller found on Falcon motors.

In **theory**, connecting to a TalonFX motor controller is as simple as creating a variable with the correct type and passing in the CAN ID 

> The CAN ID is the address of the motor on the network with all other motor controllers and encoders.

> If you don't know the CAN ID of a CTRE, the Tuner X software can show you each device on the network and information such as ID and configurations and is also useful for testing (more on that in the Tuner X section below).

As an example:
```
constexpr int CAN_ID = 3;

ctre::phoenix6::motorcontrol::can::TalonFX talon_fx{CAN_ID};
```


Unfortunately, this example code only works if you initialize the variable after the Robot class is initialized, because the TalonFX class relies on some functionality in WPILib that only works once the Robot class is running and connected to the robot.

For example, if you make a class titled “Drivetrain” that initializes each TalonFX variable in the class's constructor, and then create an instance of the class (variable with the class's type) in the Robot class, then this code works:
```
// Drivetrain.hpp
#include <ctre/phoenix6>
class Drivetrain
{
using namespace ctre::phoenix6;

private:
    motorcontrol::can::TalonFX falcon_1;
    ...
    motorcontrol::can::TalonFX falcon_4;
public:
    Drivetrain()
    {
    falcon_1 = motorcontrol::can::TalonFX{1};
    ...
    falcon_4 = motorcontrol::can::TalonFX{4};
    }
}

// Robot.hpp

#include "Drivetrain.hpp"

class Robot
{
private:
    Drivetrain drivetrain{}; // Initalizes the drivetrain variable, which then initializes/connects to each TalonFX
public:
    Robot();
    void RobotInit() override;
    void RobotPeriodic() override;
    ...
}
```

TalonFX is a very powerful controller that has a lot of functionality

### How to use it:

## CANCoder

### How to use it:

## Tuner X

## Documentation

To learn more about the Phoenix ecosystem, check out their [website](https://pro.docs.ctr-electronics.com/en/latest/index.html).

For specific information on utilizing the library/API, reference their [user guide](https://pro.docs.ctr-electronics.com/en/latest/docs/api-reference/api-usage/index.html).

For even more detailed information, you can look through the entire API's documentation [here](https://api.ctr-electronics.com/phoenix6/release/cpp/) (the same information that would show up if you hover over functions or variables in VSCode).