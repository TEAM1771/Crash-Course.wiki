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

Assuming the arm's motor controller is properly configured and tuned, the following will raise the arm to 30 degrees when pressing the triangle button, and lower it back down when releasing.

**TimedRobot** excels at providing a no-frills, simple way to directly control systems. However, you may start to notice limitations with something called State Management. 

# What is State Management?

Let's go back to that arm example from earlier. Our 2023 robot, Blackjack, actually used a double-jointed arm to score game pieces on poles, but it required a lot more logic to control.

For example, a number of conditions needed to be met before the arm was allowed to extend.
* The arm should be holding a game piece
* The robot should be in position (or nearing position) to score
* The operator should be holding a trigger, indicating it is safe for the arm to extend

With your knowledge of **logic statements**, you probably recognize the opportunity to apply `if` statements, something like so
```
if (gamePieceHeld() && robotInPosition() && operator.GetR2Button())
{
   arm.extend();
}
else
{
   arm.retract();
}
```

But now let's imagine, what happens if the robot gets pushed slightly out of position while the arm is extended. Should the arm immediately retract? No, because depending on the situation, that could actually damage the arm. 

So, we want a way of checking if the robot has previously "met tolerance" for being in position to score, regardless of whether the robot is still in that position. Enter, a **state variable**.

```
static bool robot_previously_in_position = false;
if (robotInPosition())
{
    robot_previously_in_position = true;
}

if (gamePieceHeld() && robot_previously_in_position && operator.GetR2Button())
{
   arm.extend();
}
else
{
   arm.retract();
}
```

A **state variable** is simply a way of recording the current or past state of the robot or its subsystems.

For example, a state variable might indicate whether the robot has completed an action, which can be used to indicate that the next action should be run.

```
static bool arm_not_yet_extended = false;

if (game_piece_held && robot_previously_in_position && operator.GetR2Button())
{
    if (arm_not_yet_extended)
    {
        arm.extend();
        arm_not_yet_extended = arm.inTolerance(); // Returns true when arm has reached "extended" position
    }
    else
    {
        scoreGamePiece();
        game_piece_held = false;
    }
}
else ...
```

However, state variables can quickly become a nightmare when trying to represent the complex states of a robot.
![image](https://github.com/user-attachments/assets/3a471b63-bfb1-495a-8c0d-66d6d37da7a8)
