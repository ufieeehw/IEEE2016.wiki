## Motor Wiring:

Wire colors for pololu gearmotors:

Modified   | Stock  | Function
----------------------------------
Black      | Red    | Motor VCC
White      | Black  | Motor GND
Gray       | Green  | Encoder GND
Purple     | Blue   | Encoder VCC
Blue       | Yellow | Encoder A White  | Encoder B

Connecting to the robot:

Motor Encoders:
Port A:
PIN1 - LR White
PIN2 - LF Yellow
PIN3 - LR Yellow
PIN4 - LF White

PORT B:
PIN0 - RF Yellow
PIN1 - RR White
PIN2 - RF White
PIN3 - RR Yellow

Connect + and - to the power pins in the proto area, and power with 5v.

Pololus:
Blue pins connect to CS output on the Pololus, but are currently not implemented.
Port F:
AVR  | Cable  | Pololu
--------------------------
PIN0 | Black  | M1EN
PIN1 | Red    | M1INA
PIN2 | Green  | M1INB
PIN3 | Yellow | M1PWM
PIN4 | Yellow | M2PWM
PIN5 | Green  | M2INB
PIN6 | Red    | M2INA
PIN7 | Black  | M2EN

Port E:
AVR  | Cable  | Pololu
--------------------------
PIN0 | Black  | M1EN
PIN1 | Red    | M1INA
PIN2 | Green  | M1INB
PIN3 | Yellow | M1PWM
PIN4 | Yellow | M2PWM
PIN5 | Green  | M2INB
PIN6 | Red    | M2INA
PIN7 | Black  | M2EN