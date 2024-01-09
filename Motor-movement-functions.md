# IRC state
The IR cut motor is separate from focus/zoom/iris motors.  It is not part of the motor subclass.  This function can be called directly by `Class.IRCState()`.  

`IRCState(self, state:bool) -> int`

Set the IRC state to either visible or clear filter (or other options depending on the lens model)

**input**
- state: [
    - 0: clear filter |
    - 1: visible (IR blocking) filter
]

**return**
[0]
