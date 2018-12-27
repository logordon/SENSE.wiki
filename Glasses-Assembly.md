# Assembly (Glasses)
Assembly of the _SENSE_ glasses is straightforward as all the parts are designed to be modular and fit together 1 way. Individual parts can be re-printed and replaced if they are damaged during assembly. Instructions on how to assemble the sensor mounts and RPI frame is stated below.

# Sensor Mount
The front facing mount for the 3 ultrasonic sensors are designed to fit on any generic pair of sunglasses (_I used free ones I snagged of a promotional booth_). The 5 pieces fit together 1 way and the whole system slides onto the top of sunglasses (_as shown below_). 

![SENSE Glasses Sensor Mount](https://github.com/logordon/SENSE/blob/master/Project%20Images/DSC06602.JPG)

**5 3D Printed Components Required**:
1. [Left sensor mount](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Side%20Mount%20L.stl)
2. [Center sensor & RPI camera mount](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Center%20R%20Mount.stl)
3. [Right sensor mount](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Side%20Mount%20R.stl)
4. [2 x connector rods](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Connecting%20Rod.stl)
5. [1 x SENSE Tag](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/SENSE%20Tag.stl)

**Hardware**:
* 3 x MB1030 Maxbotix LV-MaxSonar EZ3
* 1 x Raspberry Pi Camera

**Screws and Hardware**:
* 9 x **M2*5mm pan head self tapping screws**: securing the frame to the glasses and the sensors to the mounts
* 4 x **M2*6mm pan head self tapping screws**: securing the RPI cam to the frame

### Front View
![Sensor Front View](https://github.com/logordon/SENSE/blob/master/Project%20Images/sensor_view_front.JPG)

### Top View
![Sensor Top View](https://github.com/logordon/SENSE/blob/master/Project%20Images/sensor_view_top.JPG)

### Back View
![Sensor Back View](https://github.com/logordon/SENSE/blob/master/Project%20Images/sensor_view_back.JPG)

# Raspberry Pi Mount
The RPI mount is designed to hold the RPI Zero W and its necessary components on the temples (_legs of the glasses_). The base frame locks the RPI Zero W onto the temples and the accessories mount allows the ADC and momentary push-button to be mounted on as well (_shown below_).

![SENSE Glasses RPI Mount](https://github.com/logordon/SENSE/blob/master/Project%20Images/DSC06603.JPG)

**3 Components Required**:
1. [RPI Zero W frame base](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/RPi%20Zero%20W%20Backing.stl)
2. [RPI Zero W accessories frame](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Accessories%20Mount%20Base.stl)
3. [Push-button frame](https://github.com/logordon/SENSE/blob/master/CAD%20Files/Glasses/Push%20Button%20Mount.stl)

**Hardware**:
* RPI Zero W
* ADS1115 16-Bit ADC - 4 Channel
* Momentary push-button

**Screws and Hardware**:
* 4 x **M2*3mm brass knurl thread insert nuts (female thread)**: fit onto the backside of the base frame
* 4 x **M2*12mm hex socket head cap screws**: hold together the push-button frame and the accessory frame

### Top View
![RPI Side View](https://github.com/logordon/SENSE/blob/master/Project%20Images/rpi_view_side.JPG)

### Side View
![RPI Top View](https://github.com/logordon/SENSE/blob/master/Project%20Images/rpi_view_top.JPG)