# Board firmware revision
`readFWRevision(self) -> str`

Board subclass function: Get FW revision on the board. 
Replies with string value of the firmware revision response

**return**   
[string representing the FW revision (ex. '5.3.1.0.0')]

# Board serial number
`readBoardSN(self) -> str`

Board subclass function: Get the serial number of the board. 
Replies with a string representing the board serial number read from the response
board response is hex digits interpreted (not converted) as decimal in a very specific format (ex. '055-001234')

**return**  
[string with serial number]

# Set motor speed
`setMotorSpeed(self, speed) -> int`

Motor subclass function: Set the motor speed.  It should be in the range.  

**input**
- speed: speed to set [pps]

**globals**
- set currentSpeed

**return**  
[  
    OK |  
    err_range, out of acceptable range   
]

# Set respect limits
`setRespectLimits(self, state:bool)`

Motor subclass function: Set the flag to stop motor moves at the PI limits or to continue past the limits.  In some cases
the limits should be turned off to get to the target motor position.  

**input** 
- state: set or remove the limit

**globals**
- set the respectLimits class variable. 

# Set board communication protocol
`setCommunicationPath(self, path:Union[int|str]) -> bool`

Set the communication path to I2C (0), USB (1), or UART (2).  
Once the new path is set, the board will reboot and the existing path will be disabled.  
Wait >700ms for reboot before sending additional commands.  
See Theia-motor-driver-instructions (available from the website https://theiatech.com/mcr) for more information about wiring and power for the different paths.  

**input**  
- path: new path as integer or string (all caps)

**return**  
[success]

# Read motor configuration
`MCRReadMotorSetup(self, id:int) -> tuple`

Read the configuration of the motor.  The configuration includes: 
- motor type: stepper (0) or DC (1)
- use left stop: True/False
- use right stop: True/False
- max steps: maximum number of steps in the range of the motor
- min speed: (pps) minimum speed
- max speed: (pps) maximum speed  
NOTE: The returned values may be None if reading the motor setup is unsuccessful

### input: 
- id: motor id (focus/zoom/iris/IRC)

### return: 
[  
  success: True if MCR returned a valid response,  
  motor type: stepper (0) or DC (1),   
  use left stop: True/False,   
  use right stop: True/False,   
  max steps: maximum number of steps,   
  min speed: minimum speed,   
  max speed: maximum speed  
]

# Write motor configuration
`MCRWriteMotorSetup(self, id:int, useLeftStop:bool, useRightStop:bool, maxSteps:int, minSpeed:int, maxSpeed:int) -> bool`

Write the configuration of the motor. This is stored in the controller board memory for each motor and will
persist over restart of the board.  

### input: 
- id: motor id (focus/zoom/iris/IRC)
- useLeftStop: True/False (wide/far stops)
- useRightStop: True/False (tele/near stops)
- maxSteps: maximum number of steps
- minSpeed: minimum speed
- maxSpeed: maximum speed

### return: 
[True] if MCR returned a valid response
