# The CTRE Library
Cross The Road Electronics is a FRC vendor that manufactures encoders (sensors), motors, motor controllers, and more. The CTRE library, nicknamed Phoenix (version 6) allows us to communicate with and control all their products in robot code.

## Installing/including the library

To install the library, refer to CTRE's [guide](https://pro.docs.ctr-electronics.com/en/latest/docs/installation/installation.html#online) to online installation.

To use the library in code, you still need one more step. In each file you use it, type
`#include <ctre/phoenix6/"device".hpp>`

Where `device` can be TalonFX, CANcoder, etc.

## TalonFX (controls Falcon motors)

**TalonFX** refers to the integrated motor controller found on Falcon motors.

### Connecting (initalizing variable in code)

In **theory**, connecting to a TalonFX motor controller is as simple as creating a variable with the correct type and passing in the CAN ID, as well as the name of the CAN network the device is on.

The **CAN ID** is the address of the motor on the network with all other motor controllers and encoders.

> If you don't know the CAN ID of a CTRE, the Tuner X software can show you each device on the network and information such as ID and configurations and is also useful for testing (more on that in the Tuner X section below).

The **CAN network name** can either be "rio" (a blank string defaults to "rio" as well) if the device is connected to the CAN network running through the RoboRIO, or it can be the name set to the [CANivore](https://pro.docs.ctr-electronics.com/en/stable/docs/canivore/canivore-intro.html) that the device is hooked up to. This name can also be checked in Tuner X.

As an example:
```
constexpr int CAN_ID = 3;

ctre::phoenix6::motorcontrol::can::TalonFX talon_fx{CAN_ID, "rio"};
```


**Unfortunately**, this example code only works if you initialize the variable **after** the Robot class is initialized.

If you put the talon_fx variable in the body of a file (outside any class or function), it will try to connect to the motor controller before the code has finished connecting to the RoboRIO and will result in a **code crash.**

For example, if you make a class titled “Drivetrain” that initializes each TalonFX variable in the class's constructor, and then create an instance of the class (variable with the class's type) in the Robot class, then this code works:
```
// Drivetrain.hpp
#include <ctre/phoenix6/TalonFX.hpp>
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
    falcon_1 = motorcontrol::can::TalonFX{1, "CANivore"};
    ...
    falcon_4 = motorcontrol::can::TalonFX{4, "CANivore"};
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

In practice, we frequently use a style of programming called **procedural** that shys away from classes when deemed unnecessary. 

This style typically results in cleaner code, however, initialization cannot be handled as smoothly as with classes.

Instead, we create a **pointer** that on code start is not initialized (points to nothing). 

Then, we create a seperate init() function that actually initalizes (connects) the TalonFX variable, and we call this init() function in the constructor for Robot, aka Robot().

```
// Constants/CONAVATOR.hpp - we like to keep all constant (known) values in a Constants folder under include/
#pragma once

#include <ctre/phoenix6/TalonFX.hpp>
namesapce CONAVATOR // Namespaces dedicated to constants are all caps
{
    constexpr auto CAN_ID = 7;
    constexpr auto CAN_BUS = "Raptor"; // Name of CANivore
    ...
}

// Conavator.hpp
#pragma once

#include "Constants/CONAVATOR.hpp"

namespace Conavator
{
    void init();
    ...
}


// Conavator.cpp
#include "Conavator.hpp"

static std::unique_ptr<ctre::phoenix6::hardware::TalonFX> wheelie;

using namespace CONAVATOR;

void Conavator::init()
{
    wheelie = std::make_unique<ctre::phoenix6::hardware::TalonFX>(CAN_ID, CAN_BUS);
    ...
}

// Robot.cpp
#include "Conavator.hpp"

Robot::Robot()
{
    Conavator::init();
    ...
}

```

### Configuring TalonFX

Each TalonFX contains a set of **settings** that can modified either through Tuner X or through code.

> For example, you can set the IdleMode of the controller to be Coast or Break. 
> Coast will allow the motor to spin freely, while break will attempt to resist movement.

You can also set limits on how much power the motor can apply, adjust PID tuning values, and much more.

To set these configuration options, create a configs::TalonFXConfiguration variable
```
ctre::phoenix6::configs::TalonFXConfiguration CONFIGS{};
```

Each configuration option include a variety of member variables corresponding to configurations you can change.

![](https://github.com/TEAM1771/Crash-Course/blob/master/resources/talonfx-config.gif)

To apply the configuration, run the `GetConfigurator()` function on the talon_fx variable, followed by `.Apply("config name")`

```
talon_fx->GetConfigurator().Apply(CONFIGS);
```

```
// Constants/CONAVATOR.hpp - we like to keep all constant (known) values in a Constants folder under include/
#pragma once

#include <ctre/phoenix6/TalonFX.hpp>
namesapce CONAVATOR // Namespaces dedicated to constants are all caps
{
    constexpr auto CAN_ID = 7;
    constexpr auto CAN_BUS = "Raptor"; // Name of CANivore
    
    using namespace ctre::phoenix6;

    configs::TalonFXConfiguration const CONFIG = 
        []() // This is called a lambda (temp function) that runs when initalizing this variable to set each setting appropiately
    {
        configs::TalonFXConfiguration falcon_config{};
        falcon_config.MotorOutput.NeutralMode = signals::NeutralModeValue::Coast;
        falcon_config.Slot0.kV = 0.302;
        falcon_config.Slot0.kP = 0;
        falcon_config.Slot1.kP = 4;
        falcon_config.ClosedLoopRamps.DutyCycleClosedLoopRampPeriod = 0.01;
        falcon_config.Feedback.SensorToMechanismRatio = 30;
        return falcon_config;
    }();
    ...
}

// Conavator.cpp
#include "Conavator.hpp"

static std::unique_ptr<ctre::phoenix6::hardware::TalonFX> wheelie;

using namespace CONAVATOR;

void Conavator::init()
{
    wheelie = std::make_unique<ctre::phoenix6::hardware::TalonFX>(CAN_ID, CAN_BUS);
    wheelie->GetConfigurator().Apply(CONFIG);
}
```

CTRE's [guide](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/api-usage/configuration.html) explains in more detail this process.

### Running TalonFX

The TalonFX is a very powerful motor controller with many control options.

The simplest is called **DutyCycle**, and you simply provide a percentage to run the motor at between **-1** and **1** (full reverse and full forward, with 0 being stop).

```
using namespace ctre::phoenix6;

controls::DutyCycleOut request{0.0};

talon_fx.SetRequest(request);
```

For more examples, check out CTRE's [guide to “Open-Loop Control”](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/api-usage/device-specific/talonfx/open-loop-requests.html).

More advanced PID based controls include **Position** and **Velocity**.

```
void SlideDrive::drive(units::meters_per_second_t const x_speed)
{
    // Convert speed (m/s) to motor rotations/turns per second
    units::turns_per_second_t const rot_vel{
        units::turn_t{x_speed.value()} / 1_s};

    // FOC control is a specical way of controlling a motor that results in ~15% greater peak power.
    auto driver_controller = ctre::phoenix6::controls::VelocityDutyCycle(rot_vel).WithEnableFOC(true);
    driver->SetControl(driver_controller);
}
```

CTRE does a great job explaining how these modes works, and what each variable you can tune does.
Here's their [guide](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/api-usage/device-specific/talonfx/closed-loop-requests.html).

### Recieving Telemetry Data

Motor controllers not only allow controlling a motor, but also provide feedback in the form of data.

For example, you can read the temperature, position (displacement in rotations since boot), and velocity of a motor.

CTRE uses something called "Status Signals," which are variables that are used to get each specific data point from the device.

You can get one of these variables by calling the appropiate getter on the device variable

```
using namespace ctre::phoenix6;
StatusSignal<units::angular_velocity::turns_per_second_t>& velocity_getter = talon_fx.GetVelocity();
```

This variable now contains the most recent value (of velocity) transmitted by the Talon over the CAN network

To read that value, use .GetValue()

```
using namespace ctre::phoenix6;
StatusSignal<units::turns_per_second_t>& velocity_getter = talon_fx.GetVelocity();

units::turns_per_second_t const current_velocity = velocity_getter.GetValue();
```

You can also shorten this into one line

```
using namespace ctre::phoenix6;
auto const current_velocity = talon_fx.GetVelocity().GetValue();
```

You can instead choose to **save** the StatusSignal as a **pointer** variable to use on each run of a function

**WARNING**: The StatusSignal does **not** automatically refresh to get the latest value from the CAN network.

You must use `.Refresh()` to get the latest value

```
// Arm.cpp
#include "Constants/ARM.hpp"
#include <ctre/phoenix6/TalonFX.hpp>

static std::unique_ptr<ctre::phoenix6::hardware::TalonFX> boom, stick;
static ctre::phoenix6::StatusSignal<units::turn_t> *boom_pos_getter, *stick_pos_getter;

void Arm::init()
{
    using namespace ARM; // contains constants such as CAN ids and CAN bus name

    boom = std::make_unique<hardware::TalonFX>(BOOM_CAN_ID, CAN_BUS);
    stick = std::make_unique<hardware::TalonFX>(STICK_CAN_ID, CAN_BUS);

    boom->GetConfigurator().Apply(BOOM::CONFIGS);
    stick->GetConfigurator().Apply(STICK::CONFIGS);

    boom_pos_getter = &boom->GetPosition();
    stick_pos_getter = &stick->GetPosition();
}

units::degree_t Arm::getBoomPos()
{
    boom_pos_getter->Refresh();
    return units::degree_t{boom_pos_getter->GetValue().value()};
}
```

For more detail on how you can use Signal Values, [check out what CTRE has to say](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/api-usage/status-signals.html). 

## CANCoder

A CANCoder is a magnetic encoder that is used to measure the rotation of a mechanism (i.e., the rotation of each swerve module).

A CANCoder is initialized and configured in code in a very similar manner to the TalonFX above. 

```
// Constants/SWERVEMODULE.hpp
#pragma once

#include <ctre/phoenix6/CANcoder.hpp>

struct SwerveModuleInfo
{
    int const DRIVER_ID, TURNER_ID, CANCODER_ID;
    units::turn_t const MAGNET_OFFSET; // This is difference for each swerve module and must be found using TunerX
};

namespace SWERVEMODULE
{
    namespace CANCODER
    {
        configs::CANcoderConfiguration const CONFIG =
            []()
        {
            configs::CANcoderConfiguration cancoder_config{};

            cancoder_config.MagnetSensor.AbsoluteSensorRange = signals::AbsoluteSensorRangeValue::Signed_PlusMinusHalf;
            cancoder_config.MagnetSensor.SensorDirection = signals::SensorDirectionValue::Clockwise_Positive;

            return cancoder_config;
        }();
    }

    ...
}

// SwerveModule.hpp
#pragma once

class SwerveModule
{
    ctre::phoenix6::hardware::TalonFX driver, turner;
    ctre::phoenix6::hardware::CANcoder cancoder;

    SwerveModule(SwerveModuleInfo const module_info);
}

// SwerveModule.cpp
#include "SwerveModule.hpp
#include "Constants/SWERVEMODULE.hpp"

SwerveModule::SwerveModule(SwerveModuleInfo const module_info)
    : driver{module_info.DRIVER_ID, "Raptor"},
        turner{module_info.TURNER_ID, "Raptor"},
        cancoder{module_info.CANCODER_ID, "Raptor"},
{
    configs::CANcoderConfiguration cancoder_config = CANCODER::CONFIG;

    cancoder_config.MagnetSensor.MagnetOffset = module_info.MAGNET_OFFSET.value();

    cancoder.GetConfigurator().Apply(cancoder_config);

    ...
}
```

CANCoders are often used as an external sensor to a TalonFX controller, such as is the case with swerve modules.

```
configs::TalonFXConfiguration turner_config = TURNER::CONFIG;

falcon_config.Feedback.FeedbackSensorSource = signals::FeedbackSensorSourceValue::RemoteCANcoder;

turner_config.Feedback.FeedbackRemoteSensorID = module_info.CANCODER_ID;
```

CTRE explains how to do this in greater detail [here](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/api-usage/device-specific/talonfx/remote-sensors.html).

## Tuner X

Tuner X is a great software for troubleshooting issues with CTRE devices. You can find motor controllers and sensors, see their CAN ID, adjust configurations, test the motors, and much more.

The CTRE [docs](https://pro.docs.ctr-electronics.com/en/stable/docs/tuner/index.html) give a good breakdown on the software and how to use it.

## Documentation

To learn more about the Phoenix ecosystem, check out their [website](https://pro.docs.ctr-electronics.com/en/latest/index.html).

For specific information on utilizing the library/API, reference their [user guide](https://pro.docs.ctr-electronics.com/en/latest/docs/api-reference/api-usage/index.html).

For even more detailed information, you can look through the entire API's documentation [here](https://api.ctr-electronics.com/phoenix6/release/cpp/) (the same information that would show up if you hover over functions or variables in VSCode).

For more examples, check out the [examples page on CTRE's site](https://pro.docs.ctr-electronics.com/en/stable/docs/api-reference/examples/index.html).