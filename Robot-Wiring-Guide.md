# Motor Wiring

* RR = Right Rear (Black Heatshrink)
* RF = Right Front (No Heatshrink)
* LR = Left Rear (Yellow Heatshrink)
* LF = Left Front (White Heatshrink)

### Wire colors for pololu gearmotors
---
**Stock color = function**
* Red = Motor VCC  
* Black = Motor GND  
* Green = Encoder GND  
* Blue = Encoder VCC  
* Yellow = Encoder A   
* White = Encoder B  


### Motor Encoders:
---    

**PORT A:**
* PIN1 - LR White
* PIN2 - LF Yellow
* PIN3 - LR Yellow
* PIN4 - LF White

**PORT B:**
* PIN0 - RF Yellow
* PIN1 - RR White
* PIN2 - RF White
* PIN3 - RR Yellow

Connect + and - to the power pins in the proto area, and power with 5v.

### Motor Drivers
----
Blue pins connect to CS output on the Pololus, but are currently not implemented.

**AVR  -> Cable  -> Pololu**

**Port F:**   
LF:
* PIN0 -> Black  -> M1EN
* PIN1 -> Red    -> M1INA
* PIN2 -> Green  -> M1INB
* PIN3 -> Yellow -> M1PWM    

LR:
* PIN4 -> Yellow -> M2PWM
* PIN5 -> Green  -> M2INB
* PIN6 -> Red    -> M2INA
* PIN7 -> Black  -> M2EN

**Port E:**  
RF:
* PIN0 -> Black  -> M1EN
* PIN1 -> Red    -> M1INA
* PIN2 -> Green  -> M1INB
* PIN3 -> Yellow -> M1PWM  

RR:
* PIN4 -> Yellow -> M2PWM
* PIN5 -> Green  -> M2INB
* PIN6 -> Red    -> M2INA
* PIN7 -> Black  -> M2EN


**Port D**
IMU
Pins 0 - 4;