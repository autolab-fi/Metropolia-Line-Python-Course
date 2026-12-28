---
index: 1
module: module_1
task: welcome
previous:
next: test_drive
---

# Mission 1.1 Welcome to Jezero Rover Exploration

**Completion:** Pass **Check in simulator** or **Verify on robot** to complete this activity and receive the same Moodle grade. Choose either option.


## Objective

Run the supplied diagnostic on the Jezero research rover and compare the motion with the commands in the Editor.

![Beginner](https://img.shields.io/badge/Difficulty-Beginner-green)

## Introduction

Welcome, Recruit!

You are joining **Jezero Rover Exploration**: a programming mission inspired by the exploration of Mars. Your task is to develop the software for a research rover, from its first movement commands to autonomous line following and adaptive speed.

You will work with the **real Metropolia robot in a remote laboratory** and its browser simulator. The teaching arena represents an exploration area inspired by Jezero crater; it is not a scale map of Mars. The black line is a marked route or survey boundary, and coloured patches and checkpoints are teaching markers. The infrared sensors measure surface contrast, not mineral composition.

Start by learning the controls, then read the sensors, follow the survey route and improve the rover's steering and speed. No prior robotics experience is needed.

![Real Metropolia laboratory and research rover](https://raw.githubusercontent.com/autolab-fi/Metropolia-Line-Python-Course/main/images/jezero/real-laboratory.png)

*Camera frame from a recorded Metropolia robot run. This is the physical laboratory; the browser simulator is shown separately below.*

## Open the activity from Moodle

Launch each assignment from its own Moodle activity. Ondroid signs you in through LTI. You do not need a separate registration or group key. Allow pop-ups for Moodle if your browser blocks the new tab. If your session expires, open the activity again from Moodle.

## Your workspace

![Example workspace with the lesson, code editor, output and simulator](https://raw.githubusercontent.com/autolab-fi/Metropolia-Line-Python-Course/main/images/platform/ondroid-workspace-jezero-20261007.png)

* **Lesson** shows the instructions and completion requirements.
* **Editor** holds your Python program in `main.py`.
* **Output** shows printed messages, errors and verification feedback.
* **Run** shows the simulator or the **Physical lab** view.

Drag the dividers to resize panels. **Reset** in the header restores the layout. Reset in the Editor restores the starter code.

## Assignment

1. Read the starter program and predict where the rover will finish. Select **Test in simulator**. The example drives 15 cm forward and back, turns left and right, then prints `DIAGNOSTIC COMPLETE. SYSTEMS NOMINAL.`
2. Try a change. For example, put `#` before `rover.turn_right()`. Which way does the rover face now? You can change the distances, turns and printed messages. Keep movements short and stay inside the arena.
3. Choose **Check in simulator** or **Verify on robot**. To pass, move at least **3 cm** from the starting point or turn at least **15°** from the starting direction, and finish without errors within **20 seconds**. Returning to the start is fine. No particular route or printed message is required.

The simulator tracks the rover's motion. In the physical lab, the camera needs to see the movement clearly. Check **Output** for the result.

If the diagnostic is missing, save a copy of any edits you want to keep before restoring the starter code with **Reset** in the Editor.

**Check in simulator** runs your current code in the browser when simulation is available for the assignment. The image below is a close-up of the **Run → Simulator** panel after the Test Drive example. This is a simulated robot and track, not a camera feed from the laboratory.

![Close-up of the current browser simulator showing the robot and track](https://raw.githubusercontent.com/autolab-fi/Metropolia-Line-Python-Course/main/images/platform/ondroid-simulator-jezero-20261007.png)

**Verify on robot** sends your program to the physical robot. Review Output, execution status and available video or feedback when the run finishes. If the robot is busy, your submission may wait in the queue.

For 18 of the 21 core activities, a successful **Check in simulator** or **Verify on robot** completes the activity and sends the same grade to Moodle. You do not need to repeat a passed activity on the other target.

Three activities require a successful **Verify on robot**: **Electric Motors**, **Introduction to Octoliner Sensor**, and **Adaptive Speed**. You can practise these in the simulator first.

Sandbox is optional practice. Activities outside the 21 core Moodle activities retain their own completion rules.

*Screenshots captured on 7 October 2026.*

Return to Moodle and open **Test Drive** to write your own movement program.

## Continue through the course

Use **Moodle** to open the next activity. It provides the intended order of the 21 core activities; the Sandbox is optional. You do not need to find or enrol in the course again inside Ondroid.

For course questions, use the Moodle Q&A forum. For technical problems, use **Helpdesk** in the Ondroid header and include the activity name and error message.
