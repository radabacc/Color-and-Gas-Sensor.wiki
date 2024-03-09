# MQ-3 Alcohol Sensor

## Introduction
The MQ-3 alcohol sensor is a semiconductor sensor that detects the presence of alcohol vapor in the air. It is commonly used in breathalyzer devices, alcohol detection systems, and other applications where the detection of alcohol vapor is necessary.

## Specifications
- Operating Voltage: 5V DC
- Power Consumption: ~150mA
- Operating Temperature: -10°C to +50°C
- Detection Range: 0.04 - 4mg/L

## Problems when interfacing
- Setting the threshold value at a high enough value to allow for reset back to the off state. 

## Pinout
1. A0: Analog output
2. D0: Digital output
3. GND: Ground
4. VCC: 5V DC

## Usage
1. Connect the sensor to your microcontroller or development board using jumper wires.
2. Apply 5V power supply to VCC and connect GND to the ground.
3. Read analog output from pin A0 to determine if the value is above my threshold, turn on LED if above threshold. 

## Resources
- [Datasheet](https://www.sparkfun.com/datasheets/Sensors/MQ-3.pdf)
- [YouTube Video](https://youtu.be/h3aOxKe7-kY)
- [Wiring Diagram](https://github.com/radabacc/Color-and-Gas-Sensor/blob/main/mq3Fritzing.jpg)

# TCS3200 Color Sensor Module

## Introduction
The TCS3200 color sensor module is a color sensing device capable of detecting a wide range of colors. It is commonly used in color detection, sorting, and identification applications.

## Problems
- Red light is much more dominant than the other two colors, so to balance this out I had to crate threshold values for each color specifically. 
- To find these values I tested multiple ranges to pinpoint the value for normal room light so all three of the LED's were off in normal room light.
- To make sure I had the correct threshold values I implemented it in the Arduino IDE due to the easy use of the serial monitor to check the values.  

## Specifications
- Operating Voltage: 3V - 5V DC
- Operating Temperature: -40°C to +85°C
- Detection Range: Full spectrum RGB

## Pinout
1. S0: Output frequency scaling selection input
2. S1: Output frequency scaling selection input
3. S2: Photodiode type selection input
4. S3: Photodiode type selection input
5. OUT: Output frequency
6. VCC: 3V - 5V DC
7. GND: Ground

## Usage
1. Connect the sensor to your microcontroller.
2. Apply 3V - 5V power supply to VCC and connect GND to the ground.
3. Configure the output frequency scaling and photodiode type selection using pins S0 - S3.
4. Read the output frequency from pin OUT to determine which of the three LED's(Red, Green, Blue) are the more dominant color and then turn them on. 

## Resources
- [Datasheet](https://www.openimpulse.com/blog/wp-content/uploads/wpsc/downloadables/TCS3200-Datasheet.pdf)
- [YouTube Video](https://youtu.be/p-V2-cAWb7g)
- [Wiring Diagram](https://github.com/radabacc/Color-and-Gas-Sensor/blob/main/colorSensorFritzing.jpg)
