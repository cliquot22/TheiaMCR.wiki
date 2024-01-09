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
