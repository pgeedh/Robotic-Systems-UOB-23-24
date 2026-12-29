# Robotic Systems: Line Following on the Pololu 3Pi+

MSc Robotics, University of Bristol (2023-2024), unit EMATM0054

Coursework on the Pololu 3Pi+ robot: a line-following challenge with a return to the start, and a group study of how well the robot can estimate its own position and heading.

## Demo

[![Assessment 1 demo video](https://img.youtube.com/vi/1eRc8NBy3SM/hqdefault.jpg)](https://youtu.be/1eRc8NBy3SM)

[Watch the Assessment 1 run on YouTube](https://youtu.be/1eRc8NBy3SM)

## Contents

| Folder or file | What it is |
|---|---|
| [Assessment 1 code](Assessment/Assessment%201/Assessment_1) | Arduino sketch and headers for the line-following challenge |
| [Assessment 1 specification](Assessment/assesment1_%20specifiation.pdf) | The task brief from the module |
| [Assessment 2 report](Assessment/Assessment%202/Robotic_System_Report%20.pdf) | Group report on pose estimation |
| [Assessment 2 code](Assessment/Assessment%202/Data_encoders_testing.zip) | Sketch used to record the experiment data |
| [Learning material](Learning%20Material) | Module labsheets, maps and test sheets |

## Assessment 1: line following

The robot leaves the start box, joins the line, follows it through corners and intersections, and drives back to the start using odometry.

The sketch is a finite state machine:

```mermaid
stateDiagram-v2
    [*] --> DriveForwards
    DriveForwards --> AngleTurn: line found
    AngleTurn --> FollowLine: turn done
    FollowLine --> AngleTurn: corner
    FollowLine --> TurnAround: dead end
    TurnAround --> FollowLine: line found again
    FollowLine --> IntersectionTurn: intersection
    IntersectionTurn --> FollowLine: turn done
    FollowLine --> ReturnHome: end of line reached
    ReturnHome --> [*]
```

| File | Role |
|---|---|
| `linesensor.h` | Reads the five line sensors and steers by a weighted measurement |
| `kinematics.h` | Tracks position and heading from the wheel encoders |
| `encoders.h` | Counts encoder ticks with interrupts |
| `pid.h` | PID controller |
| `motors.h` | Motor driver |

To run it, open `Assessment_1.ino` in the Arduino IDE, select the board for the 3Pi+ and upload. The sensor thresholds and end coordinates are tuned to the course used in the assessment.

## Assessment 2: pose estimation

The group compared position and heading estimates from the wheel encoders and the IMU, with and without an extended Kalman filter applied afterwards in MATLAB. The robot followed a straight line, a square and a semicircle.

<table>
<tr>
<td width="33%"><img src="images/path-straight.png" alt="Estimated and actual paths on the straight line"/></td>
<td width="33%"><img src="images/path-square.png" alt="Estimated and actual paths on the square"/></td>
<td width="33%"><img src="images/path-semicircle.png" alt="Estimated and actual paths on the semicircle"/></td>
</tr>
<tr>
<td align="center">Straight line</td>
<td align="center">Square</td>
<td align="center">Semicircle</td>
</tr>
</table>

**Findings**

- Encoder estimates drift noticeably on turns.
- The gyroscope gave better heading than the encoders on the square and semicircle. The encoders were better on the straight line.
- Position from the accelerometer drifted too much to use.
- The Kalman filter helped position on the straight line and made little difference elsewhere.

Group report by Dexter Fernandes, Pruthvi Geedh and Sadashiv Vaidya.

## Credits

The labsheets, maps, test sheets and assessment specification are module teaching material from [Paul O'Dowd's course repository](https://github.com/paulodowd/EMATM0054_53_23-24). They are not my work.

## About me

I'm **Pruthvi Geedh**, a robotics and physical AI engineer in London. I studied MSc Robotics at the University of Bristol, lead solutions engineering at Neuracore and founded ARTHÉ, an open-source robotics community.

[Website](https://pruthvigeedh.com) · [LinkedIn](https://linkedin.com/in/pruthvigeedh) · [X](https://x.com/pgeedh99) · [Newsletter](https://pruthvigeedh.substack.com)

## Academic integrity

This repository is for learning and reference. Do not submit any of it as your own assessed work. Cite what you use and follow your university's rules on plagiarism, collusion and the use of AI tools. It is not official University of Bristol material.

## Licence

[MIT](LICENSE) for the Assessment code. It does not cover the module teaching material, the specification or the University of Bristol name.
