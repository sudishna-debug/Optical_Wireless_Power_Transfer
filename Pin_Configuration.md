Pin Configuration


1. Controller

Microcontroller: Arduino Uno


2. LDR Sensor Connections

Four LDR sensors are used to detect differences in light intensity around the receiver.

Sensor   Arduino Pin
LDR 1       A0
LDR 2       A1
LDR 3       A2
LDR 4       A3

3. Servo Motor

Servo Wire   Connection
Signal          D9
VCC          5V supply
GND          Common GND


4. Receiver

The photovoltaic cell is used as the optical energy receiver. Its electrical output is measured separately using suitable measurement equipment.


5. Connection Notes

- All control circuit grounds must share a common reference.
- The LDR sensors operate as voltage-divider circuits.
- The servo supply must be suitable for the motor's current requirements.
- The photovoltaic output should be measured separately from the Arduino control circuit.


6. Verification Status

The pin assignments above are a reconstructed documentation reference. They should be checked against the original prototype before being treated as verified hardware connections.
