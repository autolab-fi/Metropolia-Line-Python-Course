---
index: 35
module: module_11
task: navigation
previous: sandbox
next: perimeter
---
# Task 1 Navigation

**Completion:** Pass **Verify on robot**. The simulator is available for practice.

## Objective
Demonstrate your ability to navigate a custom route by sequentially combining distance movement and precise angle turns.

![Beginner](https://img.shields.io/badge/Difficulty-Beginner-green)

## Assignment
Your rover must navigate a specific route to collect geological samples at **4 waypoints**. A map with the exact distances and turning angles: 

![Task1](https://api.ondroid.org/media/courses/9/images/9f8ef19d0f004618b74d169dd78f0ef1.png)

**Requirements:**
1. **Movement:** Write a sequential program using `robot.move_forward_distance()` and the precision turning functions (`turn_right_angle()` or `turn_left_angle()`) to reach all 4 waypoints.
2. **Documentation:** Use comments (`#`) to clearly label each section of your journey (e.g., `# Moving to Point 1`, `# Moving to Point 2`) - at least 2 comments.
3. **Variables:** Use variables at the top of your program to store the distances and turning angles.

## Physical verification

Use the map distances and angles in the simulator. On either physical rover, visit all four checkpoints in order. Pass closer than 4 cm to each centre, including the last one. After entering the final circle, stay within 6 cm of its centre and hold still until the check finishes. The camera needs at least 0.75 seconds of steady readings. Stopping 5 cm away without first entering the circle will miss the checkpoint.

Start with the map angles on both robots. The HAMK rover already compensates for straight-line drift. Do not add a second correction to every turn. If you miss a checkpoint, inspect the first missed waypoint in the video and check the preceding distance and turn.

## Conclusion
Mission accomplished! You have successfully programmed a multi-step autonomous route.