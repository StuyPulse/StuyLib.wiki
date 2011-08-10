#Class Specifications
##stuylib.io
###Log
* A helper class for UserIO
* Handles printing logic for the UserOutput write() function, determining whether to:
    * print data to stdout
    * aggregate data, then print all at once in the end
    * write data to a logfile

###EnhancedIO
* helper for UserIO
* read/write logic for Cypress FIRSTouch board, or other driver station board of choice

###DashboardUpdater
* Similar to past Dashboard classes, it packs data and pushes it to the LabVIEW Dashboard
* All analog and digital input from the cRIO is packed to the dashboard, dashboard does not discriminate against what data to send
* Also has room in the cluster to send joystick, enhancedIO, and non-sensor data to the dashboard.
* "Stacks" graph inputs vertically, so that multiple sensors can be clearly graphed on the same LV graph
    * Think of a single graph with multiple lines, each line representing a sensor, but instead of the lines stacking upon each other, the lines are spread out, so that it looks like a [logic analyzer display](http://en.wikipedia.org/wiki/Logic_analyzer)

###UserInput
* Owns:
    * joysticks
    * EnhancedIO singleton (shared with UserOutput, too)
* getX() and getY() methods, similar to the Joystick.getX() and getY() methods of WPIlibj, except with greater flexibility in that the methods can use other input to determine X and Y axis data as well, such as buttons on a joystick.
* Contains accessor methods for a wide range of inputs on both the robot and OI side

###UserOutput
* Owns:
    * EnhancedIO singleton (shared with UserInput)
    * digitalIO (for lights on robot)
* Implements a write() function that determines whether to
    * delegate data writing to the Log class
    * send data to DashboardUpdater

##stuylib.dt
###DriveTrain
* Abstract superclass for three different drive types - tank, mecanum, and swerve drive
* Relies on a coordinate system, enabling point-oriented control
* Autonomous mode may use methods of control that rely on velocity and coordinate-location-based control, whereas teleop mode uses simpler, more direct methods

###MecanumDrive
* Contains velocity, position, and heading control implementations for mecanum drivetrains

###TankDrive
* Contains velocity, position, and heading control implementations for tank-style drivetrains

###SwerveDrive
* Contains velocity, position, and heading control implementations for swerve-drive (a.k.a. "vector drive) systems

##stuylib.util
###SensorHelper
* Is extended by end-user
* The DriveTrain uses SensorHelper children to determine what method(s) of control to utilize
* Acts as a PIDSource for feedback to coordinate drive methods  (i.e. a getAvgDistance on the encoders, or an integral of encoder & gyro movement for full X-Y position)

###XEncoder
* Extends WPIilbj Encoder, automatically sends data to a DashboardUpdater instance
* Has getAvgDistance() and getSpeed() methods

###XGyro
* Extends WPIlibj Gyro, automatically sends data to a DashboardUpdater instance

###Potentiometer
* Reports pot position from 0 to 1, automatically sends data to a DashboardUpdater instance

###Config
NOTE: Will either take the form of a java property file, or a regular config file that we make our own parser for

* Contains all necessary parameters for the DriveTrain - motors, sensors, etc
* Is passed to the DriveTrain when the DriveTrain is constructed
* Contains relationships between encoders and corresponding motors