SMART POLE GUARD SIMULATOR V2

Open index.html in Chrome, Edge or Firefox. Keep index.html, style.css and script.js in the same folder.

Features:
- Clickable circuit component illustrations and pin detail inspector.
- Power, ground, logic and signal wire paths with animated power-flow marker.
- Live slider-based sensor simulation: tilt, distance, temperature, current, battery voltage.
- RFID and solar availability toggles.
- Rule-based alert evaluation and simulated buzzer driver output.
- Normal and fault presets.
- Pin connection table based on the supplied reference.

Important: This is a browser-based functional logic/presentation simulation, not a SPICE solver, PCB CAD schematic, firmware emulator, or certified electrical design.

Pin mapping represented:
MPU6050: VCC 3V3, GND, SDA GPIO21, SCL GPIO22
ACS712: VCC 5V, GND, OUT via divider to GPIO34
DS18B20: VDD 3V3, GND, DATA GPIO4, 4.7k pull-up to 3V3
HC-SR04: VCC 5V, GND, TRIG GPIO27, ECHO via divider to GPIO26
RC522: 3V3, GND, SS GPIO17, SCK GPIO18, MOSI GPIO23, MISO GPIO19, RST GPIO16
Buzzer: GPIO25 to transistor driver; buzzer supplied from 5V
Power: 3S pack to LM2596; regulated 5V to ESP32 VIN/5V; 3.3V modules from ESP32 3V3.

Engineering safety:
- The reference 1k series / 2.2k shunt HC-SR04 ECHO divider can give about 3.44V from a 5V echo signal. Revise it so ESP32 GPIO voltage stays <=3.3V and verify with a meter.
- Verify ACS712 divider over its full current range. GPIO34 must remain within ESP32 ADC limits.
- Confirm the charger is 3S Li-ion 12.6V CC/CV compatible and use a correctly rated 3S BMS.
- Set LM2596 output to 5.0V before connecting ESP32.
- Use a transistor driver for the buzzer, not direct GPIO drive.
- Never connect this educational low-voltage prototype to live mains or energized utility conductors.
- The diagram is a logical wiring illustration, not a manufacturing-grade netlist. Check real module terminal labels before powering.
