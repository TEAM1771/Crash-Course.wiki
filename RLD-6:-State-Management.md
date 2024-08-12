So far, we've explored the basics of writing **TimedRobot** code, **interacting** with robot hardware using vendor libraries, and **retrieving** user input data from controllers. 

With these tools we can already control a plethora of robot systems.

```
#include <frc/PS4Controller.h>
#include <ctre/phoenix6/TalonFX.hpp>


frc::PS4Controller ps4{0};
ctre::phoenix6::hardware::TalonFX arm_motor{3, "rio"};


void Robot::TeleopPeriodic()
{
    using namespace ctre::phoenix6;
    if(ps4.GetTriangleButton())
    {
        controls::PositionDutyCycle request{30_deg};

        arm.SetControl(request);
    }
    else
    {
        controls::PositionDutyCycle request{0_deg};

        arm.SetControl(request);
    }
}
```