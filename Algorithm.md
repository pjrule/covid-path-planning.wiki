We want to find an optimal path for the robot, minimizing time while guaranteeing that every point in the room is disinfected. This is difficult, so we make the simplifying assumption that the robot has infinite speed. In other words, we assume that the robot can teleport between different locations, waiting at each location for some amount of time required to disinfect the room. In practice, the time the robot spends traveling is negligible in comparison to the total time it takes to disinfect the room, so this simplification is reasonable. We search for an discrete approximation to the optimal solution (which, under the assumption of infinite speed, may look like a continuous distribution).

[General approach - LP algorithm]

[Does not guarantee that entire room is covered. Algorithm can be adapted in numerous ways:]

### 1. "Worst Cast Scenario": Strong Visibility + Strong Distance + ...
[...]

### 2. "Branch-and-Bound Scaling"
[...]

### 3. Etc.
[Other combinations are possible - ie. use strong visibility, followed by branch-and-bound]