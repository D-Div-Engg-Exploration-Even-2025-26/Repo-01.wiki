| Questions | Answers | Objective | Function | Constraint |
|-----------|---------|-----------|----------|------------|
| To design an interactive marble maze game | To design an interactive and skill-based marble maze game | yes |  |  |
| How will the Arduino control the servos to tilt the maze board? | The Arduino processes input from a joystick or controls to drive the servos |  | yes |  |
| What power supply constraints must be considered for stable operation? | The system must operate within 5V–6V supply to ensure stable performance |  |  | yes |
| What budget limitations must the prototype adhere to? | Budget limitations require the prototype to stay under 3000 |  |  | yes |
| What is the design goal of the prototype? | To create a compact and portable gaming prototype | yes |  |  |
| How does the maze board tilt? | Two motors control tilt along the X and Y axes based on joystick input |  | yes |  |
| Are there material restrictions for the board? | The board must be lightweight yet rigid to allow accurate tilting |  |  | yes |
| What safety measures should be taken in the circuit? | Proper wiring and insulation must be used to avoid short circuits |  |  | yes |
| How does the joystick influence the marble movement? | The joystick controls servo angles to tilt the board directionally |  | yes |  |
| What safety constraints must be considered? | Electrical connections must be insulated to prevent short circuits |  |  | yes |
| What is the learning objective of the project? | To understand servo interfacing and embedded system control | yes |  |  |
| How is stability maintained during tilting? | Balanced mounting and calibrated servo angles ensure smooth motion |  | yes |  |
| What structural goal must the base support achieve? | To build a stable and vibration-free support structure | yes |  |  |
| What environmental constraint should be considered? | The system should operate in dry conditions to avoid electrical damage |  |  | yes |
| How does the system reset the board position? | The Arduino returns servos to the neutral 0° position |  | yes |  |


## Problem Definition

The problem is to design and develop a microcontroller-based servo-operated ball maze system that provides precise and controlled tilting along two axes (X and Y). Traditional maze boards rely on manual hand movement, which lacks accuracy and repeatability. Therefore, an embedded system solution is required to control platform inclination using PWM-driven servo motors interfaced with an Arduino.
