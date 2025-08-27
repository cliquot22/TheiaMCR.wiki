# Move responses
The response buffer is not cleared when read.  To be sure the response buffer refers to the most recent movement command, a serial number or firmware revision can be requested.  This will change the first response byte from a movement response (0x74) to a different value (0x79 or 0x76).  This way, when the response is read and the first byte is 0x74, you can be sure this was for the most recent move.  
```
focus.home()              # response [0x74 0x00 0x0D]
board.readFWRevision()    # response [0x76 0x05 0x03 0x01 0x00 0x00 0x0D]
focus.moveAbs(1000)       # response [0x74 0x00 0x0D]
```

If the move failed (second byte 0x01), check the top class variable `boardConnectionState` to see if the com port is still connected or has been automatically reconnected.  The number of automatic reconnections is counted in `boardConnectionRestarts`.  

# Home
`home(self) -> int`

Motor subclass function: Send the motor to the PI location by moving 110% of the maximum number of steps.  The motor
will automatically and instantly stop at the PI location.  From the PI position, the motor will step back ~100 steps 
and then forward to the PI at a slower pace to avoid overshooting the position. The respectLimits variable will be reset
to the original value after doing the home movement.  

**input**
- none

**globals** 
- set currentStep
- read currentSpeed

**return** 
[  
    OK |   
    err_bad_move: (PI was nto set or triggered (call motorInit first))  
]

## Motor home speed
The motor homing routine can be set by changing the variable `motor.slowHomeApproach = True/False`.  If this is set to False (the default), the motor will seek the home PI position and stop.  If it is set to True, the motor will do an additional jog away from the home position, then seek the home PI position a second time at a slower speed.  

# Move absolute
`moveAbs(self, step:int) -> int`

Motor subclass function: Move the motor to the home position (see the home function above) then to the absolute step number.  
The step must be an integer step number and can not be outside the PI position (i.e. can't be 8000 if the PI position is 7800)

**input** 
- step: the final target step to move to (NOTE: backlash is compensated for because the abs move will always move away from the PI position. )

**return**
[  
    OK |   
    err_bad_move: if there is a home error |   
    err_param: if there is an input error
]

# Move relative
`moveRel(self, steps:int, correctForBL:bool=True) -> int`

Motor subclass function: Move the motor by a number of steps.  This can be positive or negative movement.  
By default this will compensate for backlash in the motor when moving towards the PI limit position.  
Steps won't exceed the motor limits but PI trigger will stop the motor.  If the steps go beyond the 
hard stop, the step counter will be off and the motor will have to be home initialized.  

**input**
- steps: the number of steps to move
- correctForBL (optional, True): set true to compensate for backlash when moving away from PI limit switch.  

**return**
[  
    OK |  
    err_bad_move: if there is a move error  
]

# IRC state
The IR cut motor is part of the motor class but has very limited functions available.  It can only be set to 2 states.    

`IRC.State(self, state:int) -> int`

Set the IRC state to either visible or clear filter (or other options depending on the lens model)

**input**
- state: [  
    0: clear filter |  
    1: visible (IR blocking) filter  
]

**return**
[new state (0 | 1) | errorCode (<0)]
