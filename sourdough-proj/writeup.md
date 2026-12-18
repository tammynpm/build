## Project Overview

This is a sourdough mixer that monitors the dough conditions in real time. The goal of the project was to make a system that can feed the sourdough based on its temperature and how much it has risen, instead of only using a fixed timer.

## Hardware

The hardware I used includes:

- DHT11 for temperature and humidity
- HC-SR04 for measuring the dough height
- DC motor and spindle for mixing and feeding
- Servo for moving the scraper
- Button for manual feeding
- ESP32 DevKit as the microcontroller
- L298N motor driver for controlling the DC motor
- 8.4 V power supply connected through a serial terminal connector

## Implementation

The ESP32 reads the temperature and humidity from the DHT11 and uses the temperature to change the feeding interval. If the temperature is higher, the dough is expected to ferment faster, so the system feeds sooner. If it is colder, the system waits longer.

The HC-SR04 checks the dough height every few seconds. After a feed, the program keeps track of the closest distance measured. When the dough rises and then starts falling back down, the system detects that it has crested and can start another feed. The system also skips an automatic feed if the container level looks too low. A button can be used to manually start a feed.

The circuit and hardware setup are shown below.

![Circuit and hardware setup](images/circuit.jpg)

I also made multiple versions of the spindle. The first version had problems with strength and support, so I made a second version and changed the design.

![Spindle version 1](images/spindlev1.jpg)
![Spindle version 2](images/spindlev2.jpg)

The lid also went through multiple versions so that the parts could fit together better.

![Lid version 1](images/lidv1.jpg)
![Lid version 2](images/lidv2.jpg)

## Results and Limitations

The prototype was able to read the sensors, control the motor and servo, and respond to different feeding conditions. It can change the feeding time based on temperature, detect when the dough has crested, skip a feed when the container is running low, and allow a manual feed.

## Future Improvements

The spindle broke into three different parts when I put it in my bag and brought it home. To avoid this next time, I will come up with a way to put my designs more flat on the surface to minimize the support. I could also use a higher percentage of infill and make the connections between the parts stronger.

I would also like to improve the sensor calibration and make the enclosure stronger. A better temperature and humidity sensor could make the feeding decisions more accurate.

## Conclusion

This project was a lot of fun. I learned to work with a different motor this time. The DC motor was a step up from what I was used to, which was servo and stepper motors. I also CAD designed again for more parts, which took the most time. The project helped me learn how the mechanical design, electronics, and code all have to work together for the system to function.
