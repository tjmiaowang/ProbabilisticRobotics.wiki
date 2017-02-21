2.1 INTRODUCTION
At the core of probabilistic robotics is the idea of estimating state from sensor data.
State estimation addresses the problem of estimating quantities from sensor data that
are not directly observable, but that can be inferred. In most robotic applications,
determining what to do is relatively easy if one only knew certain quantities. For
example, moving a mobile robot is relatively easy if the exact location of the robot
and all nearby obstacles are known. Unfortunately, these variables are not directly
measurable. Instead, a robot has to rely on its sensors to gather this information.
Sensors carry only partial information about those quantities, and their measurements
are corrupted by noise. State estimation seeks to recover state variables from the data.
Probabilistic state estimation algorithms compute belief distributions over possible
world states. An example of probabilistic state estimation was already encountered in
the introduction to this book: mobile robot localization.
The goal of this chapter is to introduce the basic vocabulary and mathematical tools
for estimating state from sensor data.