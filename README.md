# Potentiometer-Controlled-LED-bar-using-Arduino-Uno-simulation
Using a potentiometer to control how many LEDs light up on a 10 segment LED bar. The Arduino Uno reads the knob's voltage on pin A0, converts it to a level from 0 to 10, and switches on that many LEDs. Each LED has a 220 Ω current-limiting resistor, and the circuit is simulated in Wokwi.

1. Objective / Problem Statement
A potentiometer controls how many LEDs light up on a 10-segment LED bar. The Arduino Uno reads the knob's voltage on pin A0, converts it to a level from 0 to 10, and switches on that many LEDs.

2. Tools & Setup
- Wokwi simulator
- Arduino Uno
- Potentiometer (5V, GND, A0)
- 10-segment LED bar graph (anodes on digital pins 2–11, cathodes to GND)
- Ten 220 Ω resistors

3. Process
1. Read analog input on pin A0 (0 to 1023).
2. Convert to LED count (0 to 10) using: count = (value * 11L) / 1024.
3. Turn on LEDs 0 through count - 1 on pins 2–11.
4. Print the count to Serial Monitor at 9600 baud every 100 ms.

4. Result
Turning the potentiometer lights up 0 to 10 LEDs in sequence and prints the matching count in the Serial Monitor.

5. Conclusion
Demonstrates analog reading, integer scaling, and multi-pin digital output control in Wokwi.
