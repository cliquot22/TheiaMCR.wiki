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
