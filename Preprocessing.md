The algorithms described [[here|Algorithm]] require two closed polygons as inputs. Specifically, we need polygons describing
1) The "room" region: the areas the robot needs to disinfect
2) The "guard" region: areas the robot can move to

In reality, we have a 2D LiDAR scan of the room provided by the [map_server](http://wiki.ros.org/map_server) package, from which we must construct the two polygons.

## 1. Construction of the room region

OpenCV contour detection is used to construct an initial polygon from "occupied" regions. However, we can't use this polygon immediately for two reasons:

<ol type="a">
  <li>The LiDAR sensor is at lower height than the UV light, and it detects tables, chairs, and other furniture as walls. In reality, the UV light should disinfect these objects.</li>
  <li>Complex contours caused by noise can result in extremely long disinfection times. If there are points that are visible to only a few places in the room, the robot is forced to stay at each of these places for a significant amount of time. This inflates the time required to disinfect the room.</li>
</ol>

To solve these issues, we simplify the polygon, assuming that the room is rectilinear (ie. all walls lie at right angles to each other). The simplification algorithm was adapted from Alexander Gribov's paper [Searching for a Compressed Polyline with a Minimum Number of Vertices](https://arxiv.org/abs/1504.06584) (see *Section V: Optimal Compression By Orthogonal Directions*). We search for the rectilinear polygon with the minimum number of vertices that always remains within a certain tolerance of the original polygon.


## 2. Construction of the guard region

The location of the robot is denoted as the location of the center of the robot. As such, a buffer equal to the radius of the robot is applied to the room region to prevent it from running into walls. To account for furniture that was removed in (1), a similar buffer is applied to the original LiDAR data to filter out locations that are too close to occupied spaces.