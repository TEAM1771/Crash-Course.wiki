# The REV Library

REV is a popular vendor that makes lots of parts for FRC. In addition to mechanical parts, they manufacture electronics, including motors and motor controllers. The REV library allows us to communicate with, configure, and control these motor controllers (called SparkMaxes) through robot code.

## SparkMax

REV's SparkMax is a motor controller, which basically means it controls how much power to provide to the motor. In addition, it takes encoder (sensor) values from the motor and sends them to the RoboRio. This allows us to see the speed, position, temperature, etc. of the motor.

### Making a SparkMax variable

### Customizing settings

### Driving a SparkMax

### Advanced Functionality

## Documentation

Just like WPILib, REV has 2 libraries.

- The [main documentation](https://docs.revrobotics.com/sparkmax/) is a very detailed resource with step-by-step instructions and lots of information regarding every aspect of utilizing a SparkMax in code.

- REV also has [API documentation](https://codedocs.revrobotics.com/cpp/namespacerev.html) that you can access in WPILib by hovering over things from REV's library, such as function arguments. This is great to see what each function does, as not everything is covered in the main documentation.