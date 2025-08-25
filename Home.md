# Theia Technologies motor control board interface
[Theia Technologies](https://www.theiatech.com) offers a [MCR600 motor control board](https://www.theiatech.com/lenses/accessories/mcr/) for controlling Theia's motorized lenses.  This board controls focus, zoom, iris, and IRC filter motors.  It can be connected to a host computer by USB, UART, or I2C connection.  This software supports virtual com port connections (USB) at this time.  
Theia's motorized lens should be connected to the MCR600 board and the board should be connected to the host computer via USB connection through a virtual com port.  
There are functions to initialize the board and motors and to control the movements (relative, absolute, etc).  The board must be initialized first using the MCRControl `__init__` function.  Then the motors must all be initialized with their steps and limit positions.  The initialization commands will create instances of the motor class for each motor which can be accessed by focus, zoom, and iris named instances.  

# Contents
[[Initialization functions|Initialization functions]]
- create a MCRControl class instance to initialize the board communications
- focusInit, zoomInit, irisInit: initialize the motors
- IRCInit: initialize the IR cut filter motor

[[Motor movement functions|Motor movement functions]]
- IRCState: set the filter switch state to 0 or 1 
(For the following functions "motor" is replaced with "focus", "zoom" or "iris")
- motor.home: send the motor to the home position and set the current step number
- motor.moveAbs: move the motor to an absolute step number after sending it to home first.  Moving to absolute step < 0 is possible if setRespectLimits(False).  
- motor.moveRel: move by a relative number of steps
- motor.setMotorSpeed: set the motor speed in pulses per second (pps)
- motor.setRespectLimits: turn on or off the home position limit stops for focus and zoom
- motor.slowHomeApproach: (True) the motor will seek the home PI position, then jog back and seek it again at a slower speed.  If it is off, the motor won't do the additional jogging.  

[[Information and setting functions|Information and setting functions]]
- MCRBoard.readFWRevision: read board firmware revision
- MCRBoard.readBoardSN: read board serial number

## Important variables

Each motor has these variables available
- motor.currentStep: current motor step number
- motor.currentSpeed: current motor speed in pulses per second (pps)
- motor.maxSteps: maximum number of steps for the full range of movement
- motor.PIStep: photo interrupter limit switch step position (within the full range of movement).  After sending the motor to home, the current step will be set to this PIStep number. 
- motor.PISide: the position of the limit switch; closer to motor step 0 (motor.PISide = -1) or closer to the maximum motor step (motor.PISide = 1).  