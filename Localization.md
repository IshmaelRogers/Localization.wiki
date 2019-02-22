# Introduction
Localization is the challenge of determining the robot's pose in a mapped environment. It implements a probablistic algorithm to filter out noisey sensor measurements. It is considered a key problem in mobile robotics and is the most fundamental problem solving when provideing mobile robots with autonomous capabilities.

Pose - is the robot's (x,y) coordinates + the orientation (theta) relative to a known start point. Usual represented as a 3x1 vector as shown below.

[x, y, theta]'
