# ECE 5 Line-Following Robot

Final project for UCSD ECE 5 (Intro to ECE), Fall 2026 — Team 43.

An ESP32-based robot that follows a line using an array of photoresistors and PID control, driving two DC motors through an L298N motor driver. The board was soldered by hand.

Full project page with photos and videos: https://sites.google.com/ucsd.edu/challenge2ece5/home

## How it works

- **Sensing:** 7 photoresistors across the front of the robot read reflected light. At startup the robot calibrates against white and black surfaces, then maps each reading to a 0–100 scale.
- **Error calculation:** the strongest photoresistor and its two neighbors are averaged (weighted) to estimate how far the line is from center.
- **Control:** a PID controller turns that error into a differential speed command for the left and right motors. Speed and the P/I/D gains are adjustable live with potentiometers on the board, so tuning could be done on the track without reflashing.

## PID tuning

We tuned differently depending on what the track demanded:

- **Speed tracks (drag race / loop):** P=58, I=0.1, D=1.00 — maximize speed, limit how sharply it turns so it doesn't scrub speed in corners.
- **Frequency sweep:** P=100, I=0.1, D=0.64 — higher P and lower speed for sharp turns and accurate line following.

General rule we settled on: if the goal is speed, raise speed and soften turning; if the goal is tracking accuracy, raise P and slow down.

## Hardware fixes during testing

- Right wheel stopped turning even at max speed — traced it to a loose motor wire and a snapped terminal tab on the motor; replaced the motor.
- Taped the photoresistors into the front chamber to hold them in place and block ambient light, which made readings much more consistent.
- Wheels were brushing the chassis in turns — slid the axles outward to add clearance.

## Code

`L298N__LineFollowingCode_ECE5_SP25.ino` — based on the ECE 5 course-provided Lab 4 code (MingWei Yeoh, Korey Huynh, and Karcher Morris), with our team's PID tuning and hardware setup. Uses the [L298N library](https://github.com/AndreaLombardo/L298N) by Andrea Lombardo.
