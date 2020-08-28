We want to find an optimal path for the robot, minimizing time while guaranteeing that every point in the room is disinfected.

**Simplifications**:  
This is difficult, so we make the simplifying assumption that the robot has infinite speed. In other words, we assume that the robot can teleport between different locations, waiting at each location for some amount of time required to disinfect the room. In practice, the time the robot spends traveling is negligible in comparison to the total time it takes to disinfect the room, so this simplification is reasonable. 
Further, we search for a discrete approximation to the optimal solution: a set of points *p_1, p_2, ...* and waiting times *t_1, t_2, ...* such that if the robot waits at each *p_i* for *t_i* seconds, the entire room is disinfected.

**Criteria for disinfection**:  
*Irradiance* is energy received per unit time per unit area. The irradiance onto a point in the room from a light source with power *P*, a distance *d* from the point, and at an angle *alpha* with the surface normal is 
```P  * cos(alpha) * 1/(4pi * d^2)```.
We want to guarantee that the total energy per unit area at each point in the room (in other words, the sum of irradiance at each stopping location multiplied by the time spent at that location) is greater than some threshold.

**General Approach**:  
[LP algorithm]

[Does not guarantee that entire room is covered. Algorithm can be adapted in numerous ways:]

### 1. "Worst Cast Scenario": Strong Visibility + Strong Distance + ...
[...]

### 2. "Branch-and-Bound Scaling"
[...]

### 3. Etc.
[Other combinations are possible - ie. use strong visibility, followed by branch-and-bound]