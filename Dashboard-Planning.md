##DashboardUpdater spec (UPDATE 8/9/11)
Similarly to how the original [DashboardUpdater](https://github.com/prog694/frc/blob/master/desdroid/src/stuy/DashboardUpdater.java) worked, pack all of the digital inputs and all of the analog inputs (directly from the cRIO at a low-ish level) and send to the dashboard. That way, location in the cluster corresponds directly to location on the physical cRIO - if you've physically wired an encoder to digital in channel 4, it'll be the 4th element in the cluster. We'll also need a section of the cluster for joystick data, a section for Enhanced I/O data (preferably set up the same way as Digital I/O data for the cRIO), and a final section for wildcard non-sensor data.

## Data to send to the dashboard
* Camera feed
* Limit switches
* Light sensors
* Pot values
* Encoder distances
* Encoder speeds?
* Gyro angle
* Voltage to motors (sort of an artificial accelerometer) (Only CAN Jaguars can report voltage I think)
* High/low gear, if applicable
* Wheel directions if swerve drive
* Servo positions
* States (logging mode, auton setting)

## Data type
* Cluster
    * Cluster of 20 booleans
    * Cluster of 20 floats
    * Cluster of 5 ints
    * Cluster of 5 strings

By the way if we ditch the "dynamic" requirement, then we can have a relatively static datatype with room to expand, and decide which pieces of data to display and which not to display on the LV side so the dashboard doesn't look messy, and we don't need to mess with the data type too much either.

### Bonus note for consideration
What size laptop are we going to use as the driver station next year? If we use a real laptop with a resolution greater than 1024 x 600, then we can resize the dashboard window to account for the increased screen real estate.