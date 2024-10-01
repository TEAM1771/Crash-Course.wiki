# What is Command Based Robot Code?

From [wpilib's website](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html), "'Command-based' programming is one possible [design pattern](https://docs.wpilib.org/en/stable/docs/software/frc-glossary.html#term-design-pattern) for robot software. It is not the only way to write a robot program, but it is a very effective one. Command-based robot code tends to be clean, extensible, and (with some tricks) easy to re-use from year to year."

In other words, Command Based is another way to write robot code (as opposed to [Time Based](https://github.com/TEAM1771/Crash-Course/wiki/RLD-1:-Timed-Robot)). It excels at handling more complex robot actions, preventing code from trying to control the same system at the same time, and also provides very elegant solutions for state management.

Command Based is best illustrated with an example

Take a look at this Timed Based code

```
static bool pressed = false;

if(controller.ButtonPressed()) {
  if(!pressed) {
    piston.Set(frc::DoubleSolenoid::kForward);
    pressed = true;
  }
} else {
  pressed = false;
}
```

This code activates a piston when the controller's button is pressed, taking care to only send a new signal when the button is pressed again.

Now, let's look at how Command Based would handle this.

`controller.Button().OnTrue(frc2::cmd::RunOnce([&piston] { piston.Set(frc::DoubleSolenoid::kForward)));`

Essentially, Command Based allows programmers to specify a "condition" and the action that should be run when the condition becomes `true`.
This is more generally called [declarative programming](https://docs.wpilib.org/en/stable/docs/software/frc-glossary.html#term-declarative-programming), "a style of software which focuses on describing _what_ a program should do, rather than _how_ it gets done."

# Core Concepts

For a more detailed explanation, please read through the [wpilib docs](https://docs.wpilib.org/en/stable/docs/software/commandbased/what-is-command-based.html), but I'll provide a brief overview of the main concepts here.

## Subsystems
**Subsystems** represent individually-controlled groups of robot hardware (think sensors, motor controllers, pneumatics, etc.) which operate together. Logic and code specific only to runnings of a specific system can then be abstracted, or hidden from the rest of the code to reduce code complexity. Additionally, subsystems can only process one command at a time. This prevents a situation where two conflicting commands try to control the same physical hardware. 

An example of a subsystem would be an intake, including a few motor controllers (that raise/lower the intake and run its rollers) and a beam-break sensor that detects game pieces. 

For more on subsystems (including some WPILIB examples), check [this](https://docs.wpilib.org/en/stable/docs/software/commandbased/subsystems.html) out.

## Commands

As mentioned, **Commands** represent actions the robot can take. Commands can _require_ subsystems, and two commands _requiring_ the same system cannot be run concurrently. Commands are powerful in that they can be chained, stacked, etc together to create complex compositions controlling entire robots. As an example, for our 2024 robot, Toothless, the command `aimPivotSpinupAndShoot` would aim the pivot, spinup the shooter wheels, and request that the intake feed the note into the shooter _once_ the pivot and shooter hit tolerance. 

Commands are only run when they are _scheduled_, either manually or by a _triggering_ condition (i.e. a button press or a state change). We'll talk more about triggers in a moment. 

[The Command Scheduler](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-scheduler.html) checks for commands to run and executes their actions, all while ensuring no commands are using the same system.

For more on commands, please check out wpilib's [command](https://docs.wpilib.org/en/stable/docs/software/commandbased/commands.html) and [command composition](https://docs.wpilib.org/en/stable/docs/software/commandbased/command-compositions.html) articles. 

![image](https://github.com/user-attachments/assets/fc9feeb0-0221-4bdc-beb1-b3ce777cb264)


