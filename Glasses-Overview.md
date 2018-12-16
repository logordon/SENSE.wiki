# OVERVIEW: SENSE GLASSES
![SENSE Glasses general diagram](https://github.com/logordon/SENSE/blob/master/Project%20Images/sense_schematic.JPG)

# Electronics (why these components?)
1. **MB1030 Maxbotix LV-MaxSonar EZ3**
* [Thorough data sheet](https://www.maxbotix.com/Ultrasonic_Sensors/MB1030.htm)
* Reliable
* Analog output simultaneous operation. Multiple ultrasonic sensors can take a range reading at the same time.

2. **Adafruit ADS1115 16-Bit 4 Channel (ADC)**
* Added functionality to RPI Zero W (RPI can only read digital)
* Enables simultaneous operation of Maxbotix ultrasonic sensors

3. **Raspberry Pi Zero W**
* Small form factor
* Bluetooth (_still working on a way to get bluetooth to work_)
* Wifi
* Powerful chip for computations

4. **Raspberry Pi Camera**
* 1080p30 video resolution
* 3280 x 2464 px photo resolution
* Small form factor

# Functionality (how it works)
![SENSE Glasses functional diagram](https://github.com/logordon/SENSE/blob/master/Project%20Images/sense_functionality.JPG)


