# Board communication
Communication can be done through the USB connection.  But the communication path can be changed from USB to I2C or UART communication as well.  For the electrical wire connection, both these paths go through the J2 connector.  See the driver instructions in the "specifications and instructions" folder at Theia's shared Dropbox folder ([TheiaTech.com/mcr](https://theiatech.com/mcr)).  

First communication with the board should be done using the USB cable.  The `setCommunicationPath()` command can be sent to change the communication path after board initialization is completed.  
```
import TheiaMCR as mcr
import time
comport = 'com4'

# create the motor control board instance
MCR = mcr.MCRControl(comport)

# New path ('USB' | 1, 'UART' | 2, 'I2C' | 0)
MCR.MCRBoard.setCommunicationPath('USB')

# Wait >700ms for reboot
time.sleep(1)
```

**input**
- path: new communication path to set as string or integer ('USB' | 1, 'UART' | 2, 'I2C' | 0)

**return**
[success]
If the new path was successfully set, the board will reboot (allow >700ms before sending new commands).  Commands will not be available on the previous (USB) communication path.  

# Board firmware revision
`readFWRevision(self) -> str`

ControllerClass function: Get FW revision on the board using `MCRControl.controllerClass.readFWRevision()`. 
Replies with the string value of the firmware revision. 

**return**   
[string representing the FW revision (ex. '5.3.1.0.0')]

# Board serial number
`readBoardSN(self) -> str`

ControllerClass function: Get the serial number of the board using `MCRControl.controllerClass.readBoardSN()`. 
Replies with a string representing the board serial number read from the response.  

**return**  
[string with serial number]

# Set motor speed
`setMotorSpeed(self, speed) -> int`

Motor subclass function: Set the motor speed (e.g `zoom.setMotorSpeed(1200)`).  It should be in the range for the motor (typically 200-1200 for focus/zoom and 10-200 for iris).  

**input**
- speed: speed to set [pps]

**return**  
[  
    OK |  
    err_range, out of acceptable range   
]

# Set homing speed
`setHomingSpeed(self, speed) -> int`

Motor subclass function: Set the motor speed used when seeking the photointerrupter home position for focus/zoom motors. This is not applicable to the iris motor.
This is not stored on the board (only in this module) but it should be in the speed range stored on the board EEPROM.  

**input**
- speed: speed to set [pps]

**return**  
[  
    OK |  
    err_range, out of acceptable range   
]

# Set respect limits
`setRespectLimits(self, state:bool)`

Motor subclass function: Set the flag to stop motor moves at the PI limits or to continue past the limits (e.g `zoom.setRespectLimits(False)`).  In some cases
the limits should be turned off to get to the target motor position.  

**input** 
- state: set or remove the limit

# Read motor configuration
`readMotorSetup(self) -> tuple`

Motor class function: Read the configuration of the motor (e.g. `zoom.readMotorSetup()`).  The configuration includes: 
- read success  
- motor type: stepper (0) or DC (1)
- use wide/far stop: True/False (left stop)
- use tele/near stop: True/False (right stop)
- max steps: maximum number of steps in the range of the motor
- min speed: (pps) minimum speed
- max speed: (pps) maximum speed  
- OK | error value  
NOTE: The returned values may be None if reading the motor setup is unsuccessful

### return: 
[  
  success: True if MCR returned a valid response,  
  motor type: stepper (0) or DC (1) or error code (<0),   
  use wide/far stop: True/False,   
  use tele/near stop: True/False,   
  max steps: maximum number of steps,   
  min speed: minimum speed,   
  max speed: maximum speed,
  errorVal: OK | error value
]

# Write motor configuration
`writeMotorSetup(self, useWideFarStop:bool, useTeleNearStop:bool, maxSteps:int, minSpeed:int, maxSpeed:int) -> bool`

Motor class function: Write the configuration of the motor (e.g `zoom.writeMotorSetup(...)`). This is stored in the controller board memory for each motor and will
persist over restart of the board.  

### input: 
- useWideFarStop: True/False (left stops)
- useTeleNearStop: True/False (right stops)
- maxSteps: maximum number of steps
- minSpeed: minimum speed
- maxSpeed: maximum speed

### return: 
[True] if MCR returned a valid response

# Check and restart serial port communication
`checkBoardCommunication(self) -> bool`

Check if the serial port is open and the MCR board is accepting and returning commands.  If the test is not successful, 
the serial port will be closed and reopened.  Communication will be attempted again.  The result of the final test is returned.  

This is a top level function (`MCRControl.checkBoardCommunication()`).  

### return:  
[True/False] result of communication with the board. 
