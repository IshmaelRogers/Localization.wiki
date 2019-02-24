# Background

The Kalman filter is an estimation algorithm that is used widely in controls. It works by estimating the value of a variable in real time as the variable is being collected by a sensor. This variable can be position or velocity of the robot. The Kalman Filter can take data with a lot of uncertainty or noise in the measurements and provide an accurate estimate of the real value very quickly.

### Applications

* Position tracking for a mobile robot
* Feature tracking

### Variations

* Kalman Filter - applied to linear systems

* Extended Kalman Filter - applied to nonlinear system

* UKF - highly nonlinear - http://ais.informatik.uni-freiburg.de/teaching/ws12/mapping/pdf/slam05-ukf.pdf

### Advantages 

Movement and Sensory measurements are uncertain, the Kalman Filter takes in account the uncertainty of each sensor's measurement to help the robot better sense its own state. This estimation is fast; happening after only a few sensor measurements.

# Example - Underwater Robotics

Consider an Underwater robot equipped with a barometer for monitoring the pressure as the robot swims through the water.

**Problems:**

* The pressure measurements from the barometer are not perfectly accurate
* Electrical noise from the sensor introduces more errors into the measurement.

**Solution**

When the pressure sensor starts collecting data, the Kalman filter begins to narrow in and estimates the actual pressure. In addition to the sensor readings, the Kalman filter accounts for the uncertainty of the sensor readings which are specific to the type of sensor being used and the environment it is being used in.

# The Process

What happens every time a measurement is recorded?

Kalman filter is an iteration of the following 2 steps:

1. Measurement update

2. State prediction

![](https://github.com/IshmaelRogers/Localization/blob/master/KalmanFilter/images/filter_example.png)

### STEPS

To begin the Kalman cycle, the system generates an initial guess about its state and takes in account of expected uncertainty.

Sensor Fusion - is the process in which the Kalman filter is used to calculate an accurate estimate of the system's state using data from multiple sensors.

# Robot Uncertainty

Ideal vs Real world

It is often useful to model robots using an "Ideal World" assumption. This assumes that sensors are 100% accurate and the robots executes perfect motion. If a mobile robot is commanded to move 40 meter due west, the robot is guaranteed to reach its desired goal in a finite amount of time. However, in the real world, robots may encounter complexities that result in the robot's movement being imprecise. These complexities can include uneven terrain, wheel slipping (in wheeled mobile robots) and environmental factors such as wind speed, temperature and humidity. In both situations the robot knows its starting position. However, In the "Real World" the same movement command will not produce the same results as in the ideal world assumption; it will like not reach the desired goal in a reasonable amount of time. Using the Real World assumption we know that sensors are inherently prone to error. Therefore, when designing a complex system using sensors, we use data sheets to gain an understanding of the limits of the sensor and design our solutions to compensate for that error.

Example:

If we record the robot moving 10 meter forward a total of 100 times we would get a plot like this: 

![](https://github.com/IshmaelRogers/Localization/blob/master/KalmanFilter/images/bellCurve.png)

This graph displays a probability distribution of the robot's final position after multiple iterations of the movement.

The X-axis is the distance traveled by the robot The Y-axis is how often the robot stopped at that distance

It should be clear that the sensor data plays an important role in the localization problem. As discussed previously, real world sensors contain a lot of noise and must be filtered out in order to be useful for any localization problem.

The robots internal belief about its state is represented by a gaussian distribution. The shape of the bell curve determines how "confident" our robot is about their current state. In an environment with only a few environmental factors, movement commands are precise and the shape of the Gaussian distribution is narrow (the robot is confident). Conversely, environments that contain many environmental factors (as is the case with a rescue mission robot), the Gaussian distribution is much wider; therefore the robot is less certain about its current state.


