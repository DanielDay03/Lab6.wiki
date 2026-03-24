# Lab 6. Moving with Purpose: Sensing and Mobility
* By: Daniel Day and Pat Faust
* Date: March 9, 2026

# Introduction
In this lab, we will use an ultrasonic sensor for detection and distance measurements. Then we will develop a program that uses the sensor to monitor distance. Using that code we can add in the motors that will be the wheels of the car in future labs. We can use the sensor to control the movement of wheels. 

# Materials
* Computer running Arduino IDE
* RedBoard
* Ultrasonic sensor
* Two motors
* Motor Drive

# Methods and Procedures

## **Part One- Learn to listen**
* Build the circuit shown below in figure 1
* Program an algorithm to read the distance from the sensor and send the value over serial
communications
* Determine the precision and resolution of the sensing system.

<img width="260" height="114" alt="image" src="https://github.com/user-attachments/assets/ee8170e2-be79-488a-8401-7667fe98a440" />

Figure 1: Circuit 1. 

## **Part Two- Move it**
* Build the circuit shown below in Figure 2
* Download cod from sparkfun to ensure both motors move correctly
* Modify code from part 1 to end commands via
serial port to move both motors with at least 3 different speeds (slow, medium, fast).
* Test the program by making the motors move as if the robot were turning right, turning left,
and going backward at any speed

<img width="548" height="349" alt="image" src="https://github.com/user-attachments/assets/7e2218ab-77ed-4b8c-8b16-78b9c0778b5a" />

Figure 2: Circuit 2

# Results

<img width="700" height="850" alt="image" src="https://github.com/user-attachments/assets/4ad6718a-37a0-47ca-8aa8-b3d9ecebf86a" />

Figure 3: Circuit built for Part 1

After constructing the circuit, we were able to use a ruler to determine how accurate the distance sensor was. Then we tried moving the sensor by 1 millimeter to see how much change in distance it would read.

<img width="700" height="850" alt="image" src="https://github.com/user-attachments/assets/f65e58b7-19ef-42ea-9af0-163273baf8fb" />

Figure 4: Circuit built for Part 2


 
# Discussion 
The resolution of the sensing system allowed us to measure differences of plus or minus 5mm.

When we moved the obstacle a small distance of 1mm we might measure differences as high as 3mm. Which tells us that at this instrument is not precise at this small of a distance change.

We found that when the motors were already turning the minimum speed number was 11. This tells that if there is not already movement then the motor does not produce enough torque to overcome the initial static friction, at that low of a speed number.

# Conclusion

In this lab, we used an ultrasonic sensor to measure distance and connected that sensing system to motor movement. The sensor was able to detect distance changes with a resolution of about ±5 mm, but it was not very precise for very small changes like 1 mm. We also tested the motors and found that they needed a minimum speed value of 11 to keep moving, showing the effect of static friction. Overall, this lab helped demonstrate how sensing and motor control can work together in a robot.