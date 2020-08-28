## Setup

```
git clone https://github.com/pjrule/covid-path-planning.git
cd final-pipeline
conda install --file requirements.txt
```

To run, edit the parameters at the top of the main.py file, then call ```python main.py```.

## Parameters
There are 3 parameters to describe input/output files:
```
INPUT_FILE               Path to pgm of room scan

INPUT_YAML               Path to yaml file with metadata for the room scan  

OUTPUT_CSV               Path to write list of waiting times  
```

There are 4 parameters used to describe the robot and the environment:
```
ROBOT_HEIGHT             Height of the UV light, in meters  

ROBOT_RADIUS             Distance from robot center to farthest point, in meters  

ROBOT_WATTAGE            Power of the UV light in Watts (ie. J/sec)  

DISINFECTION_THRESHOLD   Energy needed to disinfect a space, in Joules/meter^2
```

There are 2 parameters used in the [[preprocessing step|Preprocessing]]:
```
ORTHOGONAL_TOL           Tolerance for orthogonal simplification, in pixels

AVOID_UNKNOWN_REGIONS    Whether or not treat "unknown" pixels as "occupied"
                         when determining the spaces that the robot can move to
```

The remaining parameters are used to select an algorithm to solve the problem.
The [[algorithm documentation|Algorithm]] describes the general approach and
a few recommended configurations.
```
naive_solution          If True, the naive algorithm will be applied
                        The other algorithms parameters will be ignored

use_strong_visibility   If True, the solution assumes that the robot will only
                        see a point in the room if it can see *all* points in a
                        small neighborhood around that point

use_strong_distance    If True, the solution treats the distance between the robot
                       and a point in the room as the furthest distance between
                       the robot and a small neighborhood around the point.

scaling_method         Either 'epsilon', 'branch_and_bound', or 'none'
                       Increases the waiting times by a scaling factor to account
                       for the discretization of the room.

ROBOT_EPSILON          Size of grid for discretization of possible robot
                       locations, in meters

ROOM_EPSILON           Size of grid for discretization of locations to disinfect
                       in meters
 
```
## Example
[TODO: Show example output]