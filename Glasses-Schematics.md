# Electronic Schematics and Assembly (Glasses)
**This step will require soldering and crimping Dupont connectors**.

# Data Sheet Notes
The [LV-MaxSonar EZ data sheet](https://www.maxbotix.com/documents/LV-MaxSonar-EZ_Datasheet.pdf) should supplement the _SENSE_ glasses wiring schematic. In order for there to be a clear understanding on how the ultrasonic sensor works, **the data sheet should be thoroughly read**. More specifically, the topics listed are of immediate importance in order to understand the wiring schematic and understand why the ADC was used:
* Close Range Operation
* Pin Out Description
* General Power-Up Instruction: Calibration cycle
* Using Multiple Sensors in a single system: **AN Output Simultaneous Operation**

![Simultaneous Operation](https://github.com/logordon/SENSE/blob/master/Project%20Images/datasheet_simop.JPG)

# Wiring Schematic
![Wiring Schematic](https://github.com/logordon/SENSE/blob/master/Project%20Images/Wiring%20Schematic.JPG)

## Additional Wiring Notes (_pins used_)
### Ultrasonic Sensor Pins
* AN
* RX
* 5V
* GND

### ADC Pins
* **SCL: GPIO 3**
* **SDA: GPIO 2**
* A0 - A2
* 5V
* GND

### RPI Camera Push-button
* GPIO 24
* 3.3V