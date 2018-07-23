[[https://github.com/guimarais/PATA/pata.png|alt=octocat]]

The aim of this project is to explore different ways for estimating particle trajectories given an initial subset of trajectories. The trajectories follow some dynamics and the equations that describe the dynamics are known. In rough the idea is to jump between computing new trajectories from the dynamics or to use the existing trajectories as a basis and estimate the new trajectory by "interpolation". There are three main challenges:
1. Understand what and how can we estimate/interpolate.
2. Understand how can we make decisions on when to estimate or to simply use the physics.
3. How can we run this efficiently.
