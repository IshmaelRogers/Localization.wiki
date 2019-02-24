# Introduction to Localization
Localization is the challenge of determining the robot's pose in a mapped environment. It implements a probabilistic algorithm to filter out noisy sensor measurements. It is considered a key problem in mobile robotics and is the most fundamental problem solving when providing mobile robots with autonomous capabilities.

Pose - is the robot's (x,y) coordinates + the orientation (theta) relative to a known start point. Usual represented as a 3x1 vector as shown below.

[x, y, theta]'

# Localization Challenges

There are 3 localization problems that range simple to most difficult, depending on the the desired goal.

1. Position tracking In this problem the initial robot pose is known, the challenge is to estimate the robot's pose as it moves around an environment. Uncertainty in the robot's movements make this a challenging problem in the field. However, to compensate for the incremental errors in the robot's odomtery, the algorithm makes restrictive assumptions about the size of the error and the shape of the robot's uncertainty distribution.

2. Global localization problem In this problem, uncertainty is much higher than the position tracking problem. The robot is unaware of its initial pose and it must determine it on its on. Unlike the position tracking problem, the error in the robot's estimate cannot be assumed to be small.

3. Kidnapped robot problem This problem is similar to the Global localization one but the robot can be removed from its current position and relocated to another random position on the map. This indeed the most difficult localization problem to solve. Efforts to solve this problem are made because it can help the robot prepare for the worst possible case. More specifically, it teaches the robot to recover from localization failures and miscalculations.

# Tools

Kalman filters are best used to solve position tracking where the nature of small, incremental errors are exploited. It estimates posterior distributions of robot poses that are conditioned on sensor data.

Kalman Filter Assumptions (restrictive)

1. Gaussian-distributed noise
2. Gaussian-distributed intitial uncertainty

Kalman filters offer an elegant and efficient algorithm for localization, but the restrictions on the belief representation makes plain Kalman filters unable to handle global localization problems.

2 families of algorithms help us overcome this limitation:

1. Multi-hypothesis Kalman filter This algorithms uses a mixture of Gaussians to represent beliefs. This enables the the system to pursue multiple distinct hypotheses, each of which is represented by a separate Gaussian. In this approach, the Gaussian noise assumption is inherited from Kalman Filters. In general, all practical implementations of this algorithm extract low-dimensional features from the sensor data, thereby ignoring much of the information acquired by a robot's sensors.

2. Markov localization This form of localization represents beliefs by piece-wise constant function (i.e histograms) over the space space of all possible poses. Piece-wise constant functions are capable of representing complex multi-modal representations.

To summarize the different types of localization algorithms, we briefly revisit the each localization problem:

* The position tracking problem is much easier to solve than the global localization one, because the estimate of the robot's error is assumed to be small. Furthermore, in the global localization problem the robot is completely unaware of its pose and must estimate it with a technique called sensor fusion

* The kidnapped robot problem is useful when designing a robot that can recover from localization malfunctions and miscalculations. These are events that are likely to occur in dynamic environments where predictability is limited.

Starting with a known map of the environment, and a sensor susceptible to sensor noise like lidar or ultrasonics, the robot will start off with guesses (probabilities) about where it is relative to the start point. Over time the robots should narrow down on a precise location.

# More Localization Algorithms 

* Extended Kalman Filter - The most commonly used estimates the state of non linear models.

* Markov - a base filter localization, that maintains a probablility distribution over the set of possible poses (i.e position and orientation values of the robot.)

* Gird - histogram filter that estimates the pose of a robot using grid. See Udacity's Free Course in Artificial Intelligence for Robotics link1

* Monte Carlo - A particle filter approach that is relatively easy to implement.

* Monte Carlo Localization

* Build MCL in C++
