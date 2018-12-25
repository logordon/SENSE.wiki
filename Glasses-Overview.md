# OVERVIEW: SENSE Glasses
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
* Compatible with RPI Zero W

# Functionality (how it works)
![SENSE Glasses functional diagram](https://github.com/logordon/SENSE/blob/master/Project%20Images/sense_functionality.JPG)
1. **Audio Alerts**
Objects within 3 meters will trigger audio alerts to the user (_beeps are based on immediate threats_):
* 3 beeps = 1 m close
* 2 beeps = 2 m near
* 1 beeps = 3 m far

2. **Sector Location**
The design of the software allows for sector object detection. Audio alerts will tell the user which sector the obstacle is in. A 75 degree arc made by combining 3 ultrasonic sensors will give us 5 sectors:
* Left
* Center-left
* Center
* Center-right
* Right

3. **Bone Conduction Headset**
* Does not block the user's hearing and does not hinder the user's instincts
* Acts as background alerts
* Can be used by user with damaged eardrums/hearing, as long as the user's cochlea is healthy the bone conduction headset can be used

4. **Text-to-Speech**
* Additional functionality to allow blind users to read text, such as a menu
* Single push button to activate RPI Camera image capturing
* Google Tesseract to convert text-to-speech
