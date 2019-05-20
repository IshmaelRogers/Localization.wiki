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

# 1D Gaussian

It is worth re-emphasizing the basis of the Kalman Filter. At the core of this probabilistic algorithm is the Gaussian distribution also known as a bell curve. It can be used to represent the robot's certainty about its on pose relative to the world. For example if Hexapod Zero was commanded to execute 1 motion, the system's final location can be represented as a Gaussian, where the overall shape can illustrate how certain the robot is. Considering the real world assumption, the exact location is not certain, however the level of uncertainty is bounded.

## Role of a Kalman Filter

After a movement command or a measurement update, the KF outputs a unimoda Gaussian distribution. This is considered its best guess at the true value of a parameter

**NOTE:** Unimodal - implies a single peak present in the distribution.

**NOTE:** A Gaussian distribution is a probability distribution which is a continous function.

**Claim:** The probability that a random variable, x, will take a value between x1 and x2 is given by the integral of the function from x1 to x2.

![](https://www.codecogs.com/eqnedit.php?latex=P(x_1&space;%3C&space;x&space;%3C&space;x_2)&space;=&space;x_2\int&space;x_1&space;f_x(x)dx)

In the image below, the probability of the rover being located between 8.7m and 9m is 7%

![](https://github.com/IshmaelRogers/Localization/blob/master/KalmanFilter/images/probvdist.png)

## Mean and Variance

A gaussian is characterized by two parameters:

![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75) - mean represents the most probable occurrence.

![](https://camo.githubusercontent.com/c6fa13a61a61dc2984e8c196cc073989bea6c1a6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e7b327d) - Variance represents the width of the curve

Gaussian distributions are frequently abbreviated as:

![](https://camo.githubusercontent.com/c710eedc7984861a76302f92a94878a85856fc00/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f4e28783a2673706163653b5c6d752c2673706163653b242673706163653b5c7369676d612673706163653b5e7b327d2673706163653b29)

## Formula

![](https://camo.githubusercontent.com/edf9ba91198bc0f39e497cc885e4eb032bc7662b/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f702878292673706163653b3d2673706163653b5c667261637b655e7b5c667261637b2d28782d5c6d752673706163653b295e7b327d7d7b325c7369676d612673706163653b5e7b327d7d7d7d7b5c7369676d612673706163653b5c737172747b325c70692673706163653b7d7d)

NOTE: This formula contains an exponential of a quadratic function. The quadratic compares the value of x to ![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75). In the case that x = ![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75) the exponential is equal to 1 (e^0 = 1).

NOTE: The constant in front of the exponential is a necessary normalizing factor.

In discrete probability, the probabilities of all the options must sum to one. The area underneath the function always sums to one i.e ![](https://camo.githubusercontent.com/dfa2d23960c2253057b96e03ec9276ee3d1b38f5/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c696e742673706163653b702878292673706163653b242673706163653b64782673706163653b3d2673706163653b31)

## Coding in the 1D Gaussian in C++

The following code will allow us to calculate of a value occurring given mean and variance

~~~
#include <iostream>
#include <math.h>

using namespace std;

double f(double mu, double sigma2, double x) // create a 3 input function that takes in the mean, variance and the value variable
{

  prob = 1.0 / sqrt(2.0 * M_PI * sigma2) * exp(-0.5 * pow((x - mu), 2.0) / sigma2);  // calculate the 1D Gaussian using the formula 
  return prob; // return the results to be used throughout the program 
  
}

int main() // initialize the main function
{
cout<< f(10.0, 4.0, 8.9) << endl; // call the function with mean = 10, variance = 4.0 and x = 8.9 
return 0; 
}
~~~

Results : 0.120985

## What can be represented by a Gaussian distribution?

* Predicted Motion
* Sensor Measurement
* Estimated State of Robot

Kalman Filters treat all noise as unimodal Gaussian. However, this is not the case in reality but the algorithm is optimal if the noise is Gaussian.

NOTE: Optimal means that the algorithm minimizes the mean square error of the estimated parameters.

# Designing 1D Kalman Filters

### Naming Conventions

Since a robot is unable to sense the world around it with complete certainty, it holds an internal belief Bel() Its best guess at the state of the environment including itself.

A robot constrained to a plane can be identified with 3 state variables: two coordinates, x and y to identify its position, and one angle yaw to identify its orientation.

![](https://latex.codecogs.com/gif.latex?x_t)  **state** - Since the state of the system changes over time, we use a subscript, t, to denote the state at a particular. 

 **measurement** - Obtained through the use of sensors. We use a subscript, t, to represent the measurement obtained at time ![](https://camo.githubusercontent.com/0dff73c669e965dc2fcfeb34bd01579957ce47f8/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f74)

![](https://camo.githubusercontent.com/af3b0130f32063e77576a7a4fb6f7ee46c22a594/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f755f74) **control action** - Represents the change in state that occured between time ![](https://camo.githubusercontent.com/a889ba75ecb1db7729303c4819d8a3b2ecd3a910/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f742d31) and ![](https://camo.githubusercontent.com/0dff73c669e965dc2fcfeb34bd01579957ce47f8/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f74).

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/2steps.png)

The Kalman cycle starts with an initial estimate of the state, from there the 2 iterative steps described above are carried out.

1. Measurement update: where the robot uses sensors to gain knowledge about its environment.
2. State prediction: the robot loses knowledge due to uncertainty of robot motion.

Below we explore these 2 steps in much greater detail.

## Measurement Update 

We'll start the Kalman filter implementation with the measurement update Mean Calculation: 1-D Robot

Consider a roaming mobile robot starting at some origin. It travels the positive x direction and stops momentarily. The robot thinks its current position is near 20 m mark, but it is not very certain. Therefore, the Gaussian of the prior belief ![](https://camo.githubusercontent.com/6b07461012e2eee9c411c3cbf361d18b9b25757d/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f4e28783a2673706163653b5c6d752673706163653b3d32302673706163653b2c242673706163653b5c7369676d615e322673706163653b3d2673706163653b3929) has a wide probability distribution.

The robot then takes its very first data measurement. The measurement data, z, is more certain so it has a more narrower Gaussian represented as ![](https://camo.githubusercontent.com/248b99b4d0396e860f712a6fbeac2566d87e782f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f4e28783a2673706163653b5c757073696c6f6e2673706163653b3d33302673706163653b2c242673706163653b725e322673706163653b3d2673706163653b3329).

Given our prior belief about the robot's state and the measurement that it collected, the robot's new belief lies somewhere between the two gaussians since it is a combination of them. The new mean is a weighted sum of the prior belief and the measurement means.

NOTE: Since the measurement is more certain the new belief lies closer to the measurement label as A in the image below:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/newbelief.png)

![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75) : Mean of the prior belief

![](https://camo.githubusercontent.com/c6fa13a61a61dc2984e8c196cc073989bea6c1a6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e7b327d) : Variance of the prior belief

![](https://camo.githubusercontent.com/de07c3b05ae3e92b88ea0db1cb0a87fd28ed701f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c757073696c6f6e) : Mean of the measurement 

![](https://camo.githubusercontent.com/eefe25a1e897148e25f10dbbf8e49262dcd82ed3/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f725e32) : Variance of the measurement

When it comes to uncertainty, a larger number represents a more uncertain probability distribution. It is intuitive to assume that the new mean should be biased towards the measurement which has a smaller standard distribution than the prior. To accomplish this, the uncertainty of the prior is multiplied by the mean of the measure to give it more weight. Also, the uncertainty of the measurement is multiplied with the mean of the prior. See the equation below.

![](https://camo.githubusercontent.com/aacd4530eccc65abeabc8c74af4e5192cf962044/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d757b7d272673706163653b3d2673706163653b5c667261637b725e325c6d752673706163653b2b2673706163653b5c7369676d615e325c757073696c6f6e2673706163653b7d7b725e322b2673706163653b5c7369676d615e327d)

After applying the formula above we generate a new mean of 27.5 and a variance of 2.25 which we label on the following graph:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/newmean.png)

### Variance Calculation

The variance of the new state estimate will be more confident than our measurement because the two Gaussians provide us with more information together than either Gaussian offered alone. As a result, our new state estimate is more confident than our prior belief and our measurement. This is easily noticed by a higher peak and its narrower shape. The formula for calculating the variance is illustrated below.

![](https://camo.githubusercontent.com/0035354ddc5b944612a6d78d67f6570b4f01a46f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e325e272673706163653b3d2673706163653b5c667261637b317d7b5c667261637b317d7b725e327d2b5c667261637b317d7b5c7369676d615e327d7d)

Entering the variances from our example into this formula produces a new variance of 2.25

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/posterior.png)

![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75) : Mean of the prior belief

![](https://camo.githubusercontent.com/c6fa13a61a61dc2984e8c196cc073989bea6c1a6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e7b327d) : Variance of the prior belief

![](https://camo.githubusercontent.com/de07c3b05ae3e92b88ea0db1cb0a87fd28ed701f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c757073696c6f6e) : Mean of the measurement 

![](https://camo.githubusercontent.com/eefe25a1e897148e25f10dbbf8e49262dcd82ed3/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f725e32) : Variance of the measurement

![](https://camo.githubusercontent.com/35051f76369a8f514383fc87d324dd0a47d02dcb/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c746175) : Mean of the posterior

![](https://camo.githubusercontent.com/d24fd2e487e5c3f2b08e9c0a39ad80e4b354bd77/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f735e32) : Variance of the posterior

### Programming: Mean and Variance Formulas in C++

The following code creates a measurement_update function which is one part of the Kalman Filter Implementation

```
//the following code implements measurement_update in the Kalaman Cycle

#include <iostream>
#include <math.h>
#include <tuple>

using namespace std;

double new_mean, new_var; //initialize variables

tuple < double, double> measurement_update(double mean1, double var1, double mean2, double var2) //create a function that returns a tuple of two double data types
{
new_mean = (var2*mean1 + var1*mean2)/(var1 + var2) // calculates the new mean
new_var = (1)/((1/var2)+(1/var1)) // calculates the new variance
    return make_tuple(new_mean, new_var); // return a tuple to be used throughout the program 
}

int main()
{

   tie(new_mean, new_var) = measurement_update(10, 8, 13, 2); //unpacks the tuple into two variables 
   printf("[%f, %f]", new_mean, new_var);
   return 0;
}
```
Results: [12.40000, 1.60000]

## State Prediction

Now we address the second half of the Kalman filter's iterative cycle. The State Prediction is the estimation that takes place after an uncertain motion or an innately noisy sensor. Since the Kalman filter is an iterative process, we pick up where we left off right after the measurement update. The posterior belief that we obtained in the last step now becomes the prior belief for the State Prediction step. This can be considered the robots best estimation of its current location (and a better measurement of it's initial estimation)

The robot now executes a motion command: move forward 7.5 meters, the results of this motion is a gaussian distribution centered around 7.5 m with variance of 5 m represented as ![](https://camo.githubusercontent.com/4bc947feffdccf16d9b9b6a2dbc6bf7f3acedcb4/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f4e28783a5c6d753d372e352c2673706163653b242673706163653b5c7369676d615e322673706163653b3d3529)

### Formulas 

Calculating the new estimate aka the new posterior Gaussian:

Posterior Mean: ![](https://camo.githubusercontent.com/1a174c78a7807110514b3656e6fb0fb53f0cd05e/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75272673706163653b3d2673706163653b5c6d755f312673706163653b2b2673706163653b5c6d755f32)

Posterior Variance: ![](https://camo.githubusercontent.com/d18348a983ebd18d0e8b289aff30a81c0fe7e723/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e325e7b277d2673706163653b3d2673706163653b5c7369676d615e325f312673706163653b2b2673706163653b5c7369676d615e325f32)

PROGRAMING: THE STATE PREDICTION
~~~
//the following code implements state_prediction in the Kalaman Cycle

#include <iostream>
#include <math.h>
#include <tuple>

using namespace std;

double new_mean, new_var; // initialize the variables

tuple<double, double> state_prediction(double mean1, double var1, double mean2, double var2) //create a function that returns a tuple of 2 doubles

{
   new_mean = mean1 + mean2; // in the State Prediction step, the new mean is the sum of the prior blief's mean and the executed motion's mean. 
   new_var =  var1 + var2; // in the State Prediction step, the new variance is the sum of the prior belief's varianca and the executed motion's variance
   return make_tuple(new_mean, new_var);
}

int main()
{

   tie(new_mean, new_var) = state_prediction(10, 4, 12, 4); 
   printf("[%f, %f]", new_mean, new_var);
   return 0;
}
~~~
Results: [22.00000, 8.0000]

### 1-D Kalman Filter

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/sp_mu.png)

Below is support code to call the two functions one after the other as long as measurement data is available and the robot has motion commands.

~~~
#include <iostream>
#include <math.h>
#include <tuple>

using namespace std;

double new_mean, new_var;

tuple<double, double> measurement_update(double mean1, double var1, double mean2, double var2)//measurement_update function
{
  new_mean = (var2 * mean1 + var1 * mean2) / (var1 + var2);
  new_var = 1 / (1 / var1 + 1 / var2);
  return make_tuple(new_mean, new_var);
}

tuple<double, double> state_prediction(double mean1, double var1, double mean2, double var2) // state prediction function
{
  new_mean = mean1 + mean2;
  new_var = var1 + var2;
  return make_tuple(new_mean, new_var);
}

int main()
{
  //Measurements and measurement variance
  double measurements[5] = { 5, 6, 7, 9, 10 }; // create an array with 5 elements
  double measurement_sig = 4; // define a variance for the measurement data
  
  //Motions and motion variance
  double motion[5] = { 1, 1, 2, 1, 1 }; // create an array with 5 elements 
  double motion_sig = 2; // define a variance for the motion data 
  
  //Initial state
  double mu = 0;  //initialize the robot with a zero mean
  double sig = 1000; // initialize the robot with a variance of 1000 

  for (int i = 0; i < sizeof(measurements) / sizeof(measurements[0]); i++) { // used to loop through measurement and motion arrays.
      tie(mu, sig) = measurement_update(mu, sig, measurements[i], measurement_sig); // uses the measurement_update update the mean and variance 
      printf("update:  [%f, %f]\n", mu, sig);
      tie(mu, sig) = state_prediction(mu, sig, motion[i], motion_sig); // uses the state_prediction update the mean and the variance
      printf("predict: [%f, %f]\n", mu, sig);
  }

  return 0;
}
~~~

## Multivariate Gaussian

So far we've looked at 1-D Gaussian distributions which are useful for representing a robots internal belief about its state. We implemented this idea in a 1-D Kalman filter which is a 2 step iterative process. The 1-D robot started out with an initial estimate of its state and then initiated a motion command, u. The robot then calculated a new Gaussian distribution that was more certain than the previous two (the initial estimate, and the motion command). This calculation is passed to the state prediction step as the _prior belief_. We used this 1D model to illustrate the most simple case.

In the real world most robots models are moving in multiple dimensions; for example a robot on a plane would have an x & y coordinates to identify its position. It would be convenient if we could use multiple 1-D Gaussians to represent multi-dimensional systems. However we can't because there may be correlations between dimensions that we would not be able to model by using independent 1-D Gaussians.

## 2-D Gaussian Distributions

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/2dGaus.png)

A 2-D Gaussian can be use represent the x and y coordinates of a robot. The contour lines show variations in height. The same concepts can be applied to higher dimension Gaussian Distributions.

When we implemented the 1-D Gaussian previously, the mean,![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75), and the variance ![](https://camo.githubusercontent.com/c6fa13a61a61dc2984e8c196cc073989bea6c1a6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e7b327d) : was represented as a single value. In 2-D space, ![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75), and the variance, ![](https://camo.githubusercontent.com/c6fa13a61a61dc2984e8c196cc073989bea6c1a6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615e7b327d) is a vector that contains a mean value for each dimension.

mean is a vector: ![](https://camo.githubusercontent.com/2ef9c4d642e5791b94fc1836fe2569f40ea65038/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6d75) = ![](https://latex.codecogs.com/gif.latex?%5Cbegin%7Bbmatrix%7D%20%5Cmu_x%5C%5C%20%5Cmu_y%20%5Cend%7Bbmatrix%7D)

NOTE: An N-dimensional Gaussian would have a mean vector that are sized N by 1

Variance is also represented differently than in the 1-D example. In 2-D space it is a 2 x 2 matrix that is referred to as the covariance matrix. This matrix represents the spread of the Gaussian into two dimensions.

![](https://camo.githubusercontent.com/a7c87437a6fcb3385cc8960a4f839bb9418647f6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c5369676d612673706163653b3d2673706163653b5c626567696e7b626d61747269787d2673706163653b5c7369676d615e322673706163653b262673706163653b5c7369676d615f785c7369676d615f792673706163653b5c5c2673706163653b5c7369676d615f795c7369676d615f78262673706163653b5c7369676d615e325f792673706163653b5c656e647b626d61747269787d)

The diagonal values of the matrix represent the variance while the off-diagonal values represent the correlation terms.

NOTE: The covariance matrix is always symmetrical i.e ![](https://camo.githubusercontent.com/b5de59c69241c82fc28fc3517966bc9bb2972816/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c7369676d615f785c7369676d615f792673706163653b3d2673706163653b5c7369676d615f795c7369676d615f78). In the Case of the 2-D Gaussian the off diagonal elements are always equivalent.

### Cases

If the x and y variances are both small and equal to each other. Then the distribution will be circular. This indicates that our system is equal sure about it's position in the x and y axis.

If the x and y variances are not equal then you will be more or less certain about the location of the robot in the either the x or y axis, and vice versa. The Gaussian will become more oval.

If the correlation terms are non-zero the two axis are correlated. The results are a skewed oval. If the terms multiply out to a positive or negative value, the oval will skew to the right or the left respectively. Once you get info about one axis it will reveal information about the other due to the correlation.

The 2-D Gaussian can be modeled with the following equation:

PICTURE OF FORMULAS FOR MULTIVARIATE GAUSSIAN

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/formulas_4MVG.png)

NOTE: The eigenvalues and egienvectors of the covariance matrix describe the amount and direction of uncertainity.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/correlated.png)

The equation to model multivariate Gaussian:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/mVG_equation.png)

* D represents the number of dimensions present

## Multidimensional KF

In our one dimensional example, the system's state was represented by one variable. In 2-D the state is represented by an Nx1 vector that contains N state variables. Considering the 2-D robot, these two state variables could be its x and y position on a given map ![](https://camo.githubusercontent.com/226f2dadcf99c2fe2fca689a25bada678e6f9834/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c626567696e7b626d61747269787d2673706163653b785c5c2673706163653b792673706163653b5c656e647b626d61747269787d) ,Or the position and velocity of the robot ![](https://camo.githubusercontent.com/a4ee864d046445a1a529b18689b1a5b40a753f15/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c626567696e7b626d61747269787d2673706163653b785c5c2673706163653b5c646f747b787d2673706163653b5c656e647b626d61747269787d).

The robot's state needs to be Observable in 1D case which means it can be directly measured through sensors. However, in multi-dimensional states there may exist _hidden state variables_, such as velocity. The velocity of the robot must instead be inferred from other states and measurements. The position is observable because it can be measured directly with the various sensors.

NOTE: Hidden state variables cannot be measured with the sensors available.

In Physics, the position and velocity over time are linked through a formula:

![](https://camo.githubusercontent.com/6f23bd1229d542e78b06c8c9705b093bc6cf472c/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b7b787d273d782673706163653b2b2673706163653b5c646f747b787d5c44656c74612673706163653b74)

Looking at this one the graph, if the robot's position is given but its velocity is not, the estimate of the robot's state would look like the following:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/state_est.png)

Below are features of this Gaussian that must be understood:

1. The distribution is very narrow in the x direction implying that the robot is very certain about its position.
2. The distribution is very wide in the ![](https://camo.githubusercontent.com/1d6b0b1ff7e14768285b8958e60851387a0676f2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c646f747b787d) direction because the robot's velocity is completely unknown.

### State Prediction

Knowing the relationship between the hidden variable and observable variable is key to calculating the state prediction. To illustrate this point let's assume that one iteration of the Kalman Filter takes 1 second ![](https://camo.githubusercontent.com/c3a6e5eeff4f326515e968fd451ee3e10405f121/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c44656c74612673706163653b742673706163653b3d31). We can use the formula to calculate the posterior state for each possible velocity. For example, if the velocity is zero, the posterior state would be identical to the prior.

We can expand the above graph to show the correlation between the velocity and the location of the robot:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/correlation_vel_pos.png)

### Measurement Update

The initial belief was useful to calculate the state prediction but is not useful otherwise. The result of the state prediction is the Prior Belief for the measurement update.

If the new measurement suggests a location of ![](https://camo.githubusercontent.com/93356de49fdaddd76e62ddf05c9877d063fdef51/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b783d3530) then, we apply the measurement update to the prior, the posterior will be very small and centered around ![](https://camo.githubusercontent.com/93356de49fdaddd76e62ddf05c9877d063fdef51/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b783d3530) and ![](https://camo.githubusercontent.com/df27b6c4113ce6953415a490f10d003961eaa491/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c646f747b787d3d3530).

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/posterir_belief.png)

The results are the exact same as in the 1-D case, the Posterior Belief is just the weighted sum of the Prior Belief and the Measurement. As expected, it is more confident than either of the 2. The relationship between the two dimensions narrows down the Posterior for the ![](https://camo.githubusercontent.com/1d6b0b1ff7e14768285b8958e60851387a0676f2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c646f747b787d) axis. 

If the robot moved from, ![](https://camo.githubusercontent.com/ac6a2dddadf553be616d74202f4cf05f4ce475d4/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b783d3335) to ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20x%3D50) in 1 second, speed can be calculated. Two iterations of the Kalman filter cycle is enough to infer the robot's velocity. If we continue iterating through the measurement update and state prediction step, the robot's internal state with be updated to keep it aligned with where it is in the real world.

## Design of Multi-Dimensional KF

Linear algebra will allow us to easily work with multi-dimensional problems. We'll start with the state prediction in linear algebra form.

### State Transition

State transition function advances the state from time ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20t) to ![](https://camo.githubusercontent.com/1d820eb76eb3c1feda786396a51ad27a6a50e8b7/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b742b31). The function is the relationship between the robot's position, x, and veloctity, ![](https://camo.githubusercontent.com/1d6b0b1ff7e14768285b8958e60851387a0676f2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c646f747b787d). Let's assume that the robot's velocity is not changing.

![](https://camo.githubusercontent.com/6f23bd1229d542e78b06c8c9705b093bc6cf472c/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b7b787d273d782673706163653b2b2673706163653b5c646f747b787d5c44656c74612673706163653b74)

![](https://camo.githubusercontent.com/049458e6aa9b7e7da4d2665ae2804de32299dd1d/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b5c646f747b787d7b7d273d5c646f747b787d)

In matrix form the left side of the equation represents the posterior state . On the right is the state transition function and the prior state. The equation show how the state changes over the time period, ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CDelta%20t).

NOTE: We are only working with the means for now. A note will appear informing you when the covariance matrix discussion is near.

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cbegin%7Bbmatrix%7D%20x%5C%5C%20%5Cdot%7Bx%7D%20%5Cend%7Bbmatrix%7D%27%20%3D%20%5Cbegin%7Bbmatrix%7D%201%20%26%20%5CDelta%20t%20%5C%5C%200%20%26%201%20%5Cend%7Bbmatrix%7D%20%5Cbegin%7Bbmatrix%7D%20x%5C%5C%20%5Cdot%7Bx%7D%20%5Cend%7Bbmatrix%7D)

The State Transition Function is denoted *F and can be written as follows:

![](https://camo.githubusercontent.com/1c3236cf2e22c03e6ac1d198ecace3f6d8a3c39a/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b78273d4678)

To account for real world uncertainties the equation should also account for process noise. Therefore we introduce noise as a term in the above equation: 

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20x%27%3DFx%20&plus;noise)

![](https://camo.githubusercontent.com/62f24def995d0c199c8a10d2c613d461735a64d3/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b6e6f6973652673706163653b5c73696d2673706163653b4e28302c5129)

We move our discussion to the covariance. In that mathematics we use ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5CSigma) to represent the covariance of a Gaussian distribution. When solving the localization problem, it is common to use P to represent the state covariance.

If you multiply the state, x by F, then the covariance will be affected by the square of F. In matrix form:

In matrix form:
![](https://camo.githubusercontent.com/686a2eabeeeab022bd288390f824807411ce05b2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b50272673706163653b3d2673706163653b4650465e54)

The equation should be affected by more than just the state transition function. Additional uncertainity may arise from the prediction itself.

To calculate posterior covariance, the prior covariance is multiplied by the state transition function squared, and Q is added as an increase of uncertainity due to process noise. Q can account for a robot slowing down unexpectedly, or being drawn off course by an external influence.

![](https://camo.githubusercontent.com/dd5ad02e1a21a3e883ce056860be9d9b82698328/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b50272673706163653b3d2673706163653b4650465e542673706163653b2b51)

At this point we have updated the mean and the covariance as part of the state prediction.

### Measurement Update

Consider the example where we are tracking the position and velocity of a robot in the x-dimension, the robot was taking measurements of the location only because remember, velocity is a hidden state variable. The measurement function contains a 1 and 0.

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20z%20%3D%5Cbegin%7Bbmatrix%7D%201%20%26%200%20%5Cend%7Bbmatrix%7D%5Cbegin%7Bbmatrix%7D%20x%5C%5C%20%5Cdot%7Bx%7D%20%5Cend%7Bbmatrix%7D)

The matrix ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B300%7D%20%5Cbegin%7Bbmatrix%7D%201%20%26%200%20%5Cend%7Bbmatrix%7D) is the Measurement Function, ![](https://camo.githubusercontent.com/bff3165f16328c94bc3b2bd5002bbcdcf0f39483/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b48). It demonstatres how to map the state to the observation, ![](https://camo.githubusercontent.com/4a5a349bef59b4f2c13df350dfd7d29feda10975/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3330307d2673706163653b7a).

### Formulas for Measurement Update Step

measurement residual, ![](https://camo.githubusercontent.com/9672bab03394e72284532ea95fea7acc089c3ab8/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b79)

This formula represents the difference between the measurement and the expected measurement based on the prediction i.e a comparison of where the measurement tells us we are vs. where we think we are.

1. ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20y%20%3D%20z%20-%20Hx%27)

measurement noise, ![](https://camo.githubusercontent.com/5463fa9f43b407b282723fddce0f5f1f1349cff4/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b52)

This formula maps the state prediction covariance into the measurement space and adds the measurement noise.

NOTE: The result "S", will be used in a coming equation to calculate the Kalman Gain

2. ![](https://camo.githubusercontent.com/618288f76b274507ec58e0007184257b298ecbc0/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b532673706163653b3d2673706163653b485027485e542673706163653b2b2673706163653b52)

### Kalman Gain

The Kalman Gain determines how much weight should be placed on the state prediction and how much weight on the measurement update. It is an averaging factor that evaluates which of the measurement update or state prediction should be trusted more based on the measurement noise and the process noise.

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20K%20%3D%20P%27H%5ETS%5E%7B-1%7D)

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20x%20%3D%20x%27%20&plus;%20Ky)

The last step in the Kalman Filter is to update the new state's covariance using the Kalman Gain

Covariance calculation:

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20P%20%3D%28I%20-%20KH%29P%27)

The Kalman Filter can successfully recover from inaccurate initial estimates, but it is very important to estimate the noise parameters, Q and R, as accurately as possible because they are used to determine which of the estimate or the measurement to believe more.

# Programming the Multi-Dimensional Kalman Filter

We will now code the multi-dimesnional Kalman Filter in C++. The code below uses the C++ ```eigen``` library to define matrices and easily compute their inverse and transpose. Here is a link to the full ```eigen``` library documentation. [click here](https://eigen.tuxfamily.org/dox/group__QuickRefPage.html)

```
#include <iostream>
#include <math.h>
#include <tuple> 
#include "Core" // Eigen Library
#include "LU"   // Eigen Library

using namespace std;
using namespace Eigen; 

float measurements[3] = { 1, 2, 3 }; // an array of measurement values 


// define the kalman filter that takes in 7 parameters
// returns a tuple of 2 Matrices that contain the state and the covariance matrix P
tuple<MatrixXf, MatrixXf> kalman_filter(MatrixXf x, MatrixXf P, MatrixXf u, MatrixXf F, MatrixXf H, MatrixXf R, MatrixXf I)
{
    for (int n = 0; n < sizeof(measurements) / sizeof(measurements[0]); n++) {

        // Measurement Update
        MatrixXf Z(1, 1);
        Z << measurements[n];

        MatrixXf y(1, 1);
        y << Z - (H * x);

        MatrixXf S(1, 1);
        S << H * P * H.transpose() + R;

        MatrixXf K(2, 1);
        K << P * H.transpose() * S.inverse();

        x << x + (K * y);

        P << (I - (K * H)) * P;

        // Prediction
        x << (F * x) + u;
        P << F * P * F.transpose();
    }

    return make_tuple(x, P);
}

int main()
{

    MatrixXf x(2, 1);// Initial state (location and velocity) 
    x << 0,
    	 0; 
    MatrixXf P(2, 2);//Initial Uncertainty
    P << 100, 0, 
    	 0, 100; 
    MatrixXf u(2, 1);// External Motion
    u << 0,
    	 0; 
    MatrixXf F(2, 2);//Next State Function
    F << 1, 1,
    	 0, 1; 
    MatrixXf H(1, 2);//Measurement Function
    H << 1,
    	 0; 
    MatrixXf R(1, 1); //Measurement Uncertainty
    R << 1;
    MatrixXf I(2, 2);// Identity Matrix
    I << 1, 0,
    	 0, 1; 

    tie(x, P) = kalman_filter(x, P, u, F, H, R, I);
    cout << "x= " << x << endl;
    cout << "P= " << P << endl;

    return 0;
}
```

## Extended Kalman Filter
### Kalman Assumptions

When we use the Kalman filter, we make two very restrictive assumptions:

1. Motion and measurement models are linear
2. State space can be represented by a unimodal Gaussian distribution

These assumptions only work for a primitive robot, not ones that executes non-linear motions and can move in a circle or follow a curved path.

Why can't we use Kalman in non-linear robotics?

Given a prior distribution, i.e. an unimodal Gaussian distribution with a mean = ![](https://camo.githubusercontent.com/e66bd497e71ce9fc4378970a10363c4a60f9f649/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b5c6d75) and variance = ![](https://camo.githubusercontent.com/1915dd09795732a30be3ce65f09e95649712e7e2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b5c7369676d615e32)

When the distribution undergoes linear transformation ![](https://camo.githubusercontent.com/4bdd47b4b90391ac9ccd2a6e0342a34170bb07b9/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b792673706163653b3d6d782b62), the posterior distribution is a Gaussian with

1. ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B200%7D%20mean%20%3D%20a%5Cmu%20&plus;%20b)
2. ![](https://latex.codecogs.com/gif.latex?variance%20%3D%20a%5E2%20&plus;%20%5Csigma%5E%5C2)

This is what can happen in a state prediction.
NOTE: A linear transformation that takes in a Gaussian for an input will always have a Gaussian for an output.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/linear_trans.png)

## QUESTION

What happens if the transformation is nonlinear?

As before the prior belief is a unimodal gaussian distributiion with

mean = ![](https://camo.githubusercontent.com/e66bd497e71ce9fc4378970a10363c4a60f9f649/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b5c6d75) and variance = ![](https://camo.githubusercontent.com/1915dd09795732a30be3ce65f09e95649712e7e2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3230307d2673706163653b5c7369676d615e32)
variance = ![](https://latex.codecogs.com/gif.latex?variance%20%3D%20a%5E2%20&plus;%20%5Csigma%5E%5C2)

In this case the function is nonlinear:

![](https://camo.githubusercontent.com/a24c43e985cf04c674c0b9cc01f5359d4ebae7e2/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f662878293d5c61726374616e2673706163653b287829)

As shown below, the resulting graph is not a Gaussian distribution

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/nonlin_trans.png)

This distribution cannot be computed in closed form i.e with in a finite number of operations. In order to model this distribution, thousands of samples must be collected according to the prior distribution and passed through the function f(x) to create the desired posterior distribution. Doing this will make the filter more computationally intensive which is not what the filter is designed for.

However if we examine the graph of f(x) more closely we see that for very short intervals, the function may be approximated by a linear function.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/approximated.png)

The linear estimate is only valid for a small section of the function but, if its centered on the best estimate, (the mean) and updated with every step, it can produce accurate results.

* The mean can be updated by the nonlinear function--> f(x)
* The covariance must be updated by the linearization of the function f(x)

To calculate the local linear approximation, use the Taylor series. A function can be represented by the sum of an infinite number of terms as represented by the following formula:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/Taylor_series.png)

An infinite number of terms is not needed. An approximation can be obtained by using just a few terms. A linear approximation can be obtained by using the first two terms of the Taylor series.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/first2terms.png)

This linear approximation, which is centered around the mean, will be used to update the covariance matrix of the prior state Gaussian. Going back to the non-linear example and applying the linearization, we get:

![](https://latex.codecogs.com/gif.latex?f%28%5Cmu%29&plus;%5Cfrac%7Bf%27%28%5Cmu%29%7D%7B1%21%7D%20%28x-%5Cmu%29)

The Taylor series is simplified to a linear equation of the form y=ax + b and the transformation is applied to the prior.

## EKF vs KF

**EKF**

Either the state transformation function, measurement function or both are nonlinear. These nonlinear functions can update the mean but not the variance because it will result in a non-Gaussian distribution. To compensate, locally linear approximations are calculated and used to update the variance.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/summary.png)

## Multi-Dimensional Extended Kalman Filter

The only difference between implementing the Kalman Filter and the Extended Kalman Filter is the need to linearize a nonlinear motion or measurement function in order to update the variance.

To linearize functions of multiple dimensions, we use a multi-dimensional Taylor Series:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/multidimen_TS.png)

Just like in the 1-Dimensional Taylor series, we only need the first 2 terms:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/1st2.png)

The new term, ![](https://latex.codecogs.com/gif.latex?Df%28a%29) is the Jacobian matrix and it holds the partial derivative terms for the multi-dimensional equation

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/jacobian.png)

The Jacobian is a matrix of partial derivative that tell us how each of the components of f changes as we change the components of the state vector.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/expanded_jacobian.png)

NOTE: The rows correspond to the dimension of the function, f. The columns relate to the dimension (state variable) of x

The first element of the matrix is the first dimension of the function derived with respect to the first dimension of x.

The Jacobian is a generalization of the 1D case. In the 1D case, the Jacobian would only have the term df/dx.

### Example

We are tracking the x-y coordinate of an object. The state vector is x, with the state variables x and y

![](https://camo.githubusercontent.com/6776b25d857bfd1528b1ab8407cdb026c9e0203b/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3132307d2673706163653b783d5c626567696e7b626d61747269787d2673706163653b785c5c2673706163653b792673706163653b5c656e647b626d61747269787d)

Our sensors does not allow us to measure the x and y ccoordinate of the object directly. Our sensor measures the distance from the robot to the object, r, as well as the angle between r and the x-axis, ![](https://camo.githubusercontent.com/303af065a499fd605b68c097cab39223b064725f/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3132307d2673706163653b5c7468657461).

![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20z%3D%20%5Cbegin%7Bbmatrix%7D%20r%5C%5C%20%5Ctheta%20%5Cend%7Bbmatrix%7D)

Our state is in Cartesian representation of the world while our measurement is in polar representation. The measurement function maps the state to the observation, as so,

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/meas_function.png)

NOTE: Our measurement function must map from Cartesian to Polar coordinates.

The relationship between Cartesian and polar coordinates is non-linear, therefore there is no matrix, H, that will successfully make this conversion. Therefore, instead off using the measurement residual equation ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20y%3Dz-H%28x%27%29), that mapping must be made with a dedicated function, ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20h%28x%27%29).

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/polar_cart.png)

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/polar_cart.png)

The measurement residual equation becomes ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20y%3Dz-h%28x%27%29), the mapping must be made with a dedication function, h(x').

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/hofxprime.png)

The measurement covariance matrix cannot be updated the same way because it would turn into a non-Gaussian distribution.

Now we calculate a linearization, H and use it instead

The Taylor series for the function ![](https://camo.githubusercontent.com/e41913a12b38b0fbbb6f43f2c29333086740408d/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3132307d2673706163653b68287829), centered about the mean ![](https://camo.githubusercontent.com/ef92a3c235cf6d7fe59ab4c2a84ce1a01b64adb1/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3132307d2673706163653b5c6d75) is defined below:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/ts_hofx.png) 

The Jacobian, ![](https://latex.codecogs.com/gif.latex?%5Cdpi%7B120%7D%20Df%28%5Cmu%29), is defined below. We'll call it H since it is the linearization of measurement function, h(x).

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/H.png)

Computing each of the partial derivates, would result in the following matrix

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/compute_jacobian.png)

This matrix, H, can be used to update the state's covariance.

Extended Kalman Filter Equation

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/ekf_equations.png)

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/summary1.png)

## EKF Example

We'll take a look at a different type of vehicle taking measurements; a quad-rotor with motion constrained to the y-axis. Its State Vector can be defined as follows:

![](https://latex.codecogs.com/gif.latex?x%20%3D%20%5Cbegin%7Bbmatrix%7D%20%5Cphi%20%5C%5C%20%5Cdot%7By%7D%20%5C%5C%20y%20%5Cend%7Bbmatrix%7D)

![](https://camo.githubusercontent.com/bf3c97bfc6842290730f800ca0ff3855fe9f286a/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c6470697b3132307d2673706163653b5c706869) = roll angle

![](https://camo.githubusercontent.com/ee837d1de0a5a6a06a9f06677950a260f9f5cd36/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c646f747b797d) = velocity

![](https://camo.githubusercontent.com/13ad784e5b7845db72b1b5a91a15456d14c1f3c9/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f79) = position

The quad-rotor below is equipped with a ranger finder, so it to knows the distance between it and the wall.

In the current configuration the expected measurement to the wall would be ![](https://latex.codecogs.com/gif.latex?h%28x%29%20%3D%20wall%20-%20y). Now consider what would happen if the quad-rotor were to roll to some angle ![](https://camo.githubusercontent.com/844e55069f275529434341df68686f428e795e10/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f5c706869):

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/perp.png)

A general equation for the measurement when the quad-rotor has roll angle of phi is derived from basic trigonometry:
![](https://camo.githubusercontent.com/8a3f2b7ef0fec39388650865a078fcfb28bad4b6/68747470733a2f2f6c617465782e636f6465636f67732e636f6d2f6769662e6c617465783f682878292673706163653b3d2673706163653b5c667261637b2877616c6c2d79297d7b636f73285c706869297d)

NOTE: The cosine in the denominator makes this function non-linear. Therefore an Extended Kalman Filter is needed to estimate and linearize the function.

### Calculating H

To apply the Extended Kalman Filter, we need to calculate H, the Jacobian of the measurement model defined above.

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/Jacobian_quad.png)

Calculating the three partial derivatives will result in the following

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/partials.png)

After calculating H:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/calculated_H.png)

Now H can be used in the Extended Kalman Filter equations to update the covariance of the state.

Equations:

![](https://github.com/IshmaelRogers/Localization/raw/master/KalmanFilter/images/ekf_eqs.png)