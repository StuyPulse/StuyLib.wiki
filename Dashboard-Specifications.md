##Basic wants
* Camera streaming
* Graphing of _all_ sensory input, in the style of a [logic analyzer display](http://en.wikipedia.org/wiki/Logic_analyzer), as well as motor output
* Graphing of _all_ PID control feedback loops
* Battery voltage indicator that alerts user when battery voltage has dipped dangerously low
* Writes a log file of all received input (preferably csv formatting) to Driver Station, either onto a flash drive or the SSD
* Simple text console output

##Even cooler
* A self-checking tab: upon bootup, robot tests different actuators and sensors and indicates the status of different components

### Even cooler-er-er
* Animate log data in VIRSYS, to "watch" the match again!

##Notes
###Logic analyzer display
Besides having a tab dedicated to all of the sensory input and a tab dedicated to all of the PID loops, flexibility should allow for the grouping of a set of sensors/PID loops into individual tabs.  For example, there may be a "minibot deployment" tab, which contains graphs only related to those sensors and those loops, if available.  

