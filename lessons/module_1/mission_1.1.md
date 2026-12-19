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

The Editor already contains a diagnostic program. Read the four commands that start with `rover.` before you run it. Where do you expect the rover to finish, and which way will it face?

1. Select **Test in simulator** to practise. Watch the rover travel 15 cm forward and 15 cm backward, then turn 90° left and 90° right.
2. Compare the final position and heading with the start. The rover should return close to its starting pose. Check **Output** for the two test messages and `DIAGNOSTIC COMPLETE. SYSTEMS NOMINAL.`
3. Submit the supplied program with **Check in simulator** or **Verify on robot**. For a physical run, wait for the queue and compare the recording with your prediction. Check the verification result for your grade.

If the diagnostic is missing, save a copy of any edits you want to keep before restoring the starter code with **Reset** in the Editor.

**Check in simulator** runs your current code in the browser when simulation is available for the assignment. The image below is a close-up of the **Run → Simulator** panel after the Test Drive example. This is a simulated robot and track, not a camera feed from the laboratory.

![Close-up of the current browser simulator showing the robot and track](https://raw.githubusercontent.com/autolab-fi/Metropolia-Line-Python-Course/main/images/platform/ondroid-simulator-jezero-20261007.png)

**Verify on robot** sends your program to the physical robot. Both checks require the supplied movement sequence and completion message. Review Output, execution status and available video or feedback when the run finishes. If the robot is busy, your submission may wait in the queue.

For 18 of the 21 core activities, a successful **Check in simulator** or **Verify on robot** completes the activity and sends the same grade to Moodle. You do not need to repeat a passed activity on the other target.

Three activities require a successful **Verify on robot**: **Electric Motors**, **Introduction to Octoliner Sensor**, and **Adaptive Speed**. You can practise these in the simulator first.

Sandbox is optional practice. Activities outside the 21 core Moodle activities retain their own completion rules.

*Screenshots captured on 7 October 2026.*

Return to Moodle and open **Test Drive** to write your own movement program.

## Continue through the course

Use **Moodle** to open the next activity. It provides the intended order of the 21 core activities; the Sandbox is optional. You do not need to find or enrol in the course again inside Ondroid.

For course questions, use the Moodle Q&A forum. For technical problems, use **Helpdesk** in the Ondroid header and include the activity name and error message.
