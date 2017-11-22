Welcome to the SegbotSTEP wiki. This is where we keep the details around design decisions etc.

# Physical circuit design
* [Adafruit Feather HUZZAH](https://learn.adafruit.com/adafruit-feather-huzzah-esp8266/overview) development board based on ESP8266 @80MHz, 3.3V 4MB flash
* [GY-521 MPU6050] 3-Axis Acceleration Gyroscope 6DOF Module - Blue (https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) 
* Motor control TBD
* Circuit Layout [[image pulled from nerdpit.ca|Diagram]]   [[  image pulled from wiki|Diagram2]]
  
# IMU specs (MPU6050)
* Model: GY-521 board has MPU6050 chip mounted on it
* Color: Blue
* Material: PCB + Plastic + copper
* Chip: MPU-6050
* Power supply: 3~5V
* Communication mode: standard IIC communication protocol
* Chip built-in 16bit AD converter, 16bit data output
* Gyroscopes range: +/- 250 500 1000 2000 degree/sec
* Acceleration range: +/- 2g, +/- 4g, +/- 8g, +/- 16g
* Immersion Gold plating PCB, machine welding process to ensure quality
* Pin pitch: 2.54mm
* Great for DIY projects
* Packing list:
* 1 x Module
* 2 x Pins
* Dimensions: 0.83 in x 0.63 in x 0.12 in (2.1 cm x 1.6 cm x 0.3 cm)
* Weight: 0.18 oz (5 g)

# Development environment
* Code developed on a MAC OS X Yosemite version 10.10.5 with Arduino IDE version 1.8.2
* Code also developed on Windows 10

# Related repositories
* [MPU6050 angle calculations repository](https://github.com/va3wam/MPU6050_Segbot_Angles) 
* [Java remote control simulator for robot](https://github.com/va3wam/SegbotRemote)
* iOS remote control for robot, planned but not started
* Motor controller logic for robot, planned but not started 
