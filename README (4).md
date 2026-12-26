# xo-gui-presentation-script

Arabic speaking notes for the GUI part of the XO robot arm project discussion.

The page: https://sherifazb.github.io/xo-gui-presentation-script/

## The project it belongs to

The XO robot arm is a 5-DOF arm that plays XO against a person: Arduino UNO and a PCA9685 board driving six servos, inverse kinematics for the moves, and OpenCV reading the board. The code is in [SherifAzb/xo-robot-arm-dof-5-ik](https://github.com/SherifAzb/xo-robot-arm-dof-5-ik).

This repository holds the script for the part of the discussion that covers `xo_gui.py`, the Tkinter window that runs the game. It is written in the first person, as notes to read out loud and get comfortable with, not as code documentation.

## What the script covers

1. Intro: which part is mine, and that the window is built on top of `xo_vision.py`
2. Why a GUI at all: the game used to run from a command line with an OpenCV window and keyboard control
3. The window layout: camera on one side, arm connection and port below it, status line and board on the other
4. Threads: why the camera, the arm and the game logic cannot all run in one place
5. The camera: keeping the picture live
6. Connecting to the arm
7. Starting the game
8. The update loop that keeps everything moving
9. The buttons during play and pause
10. End of game and saving the score
11. A closing answer to "why was it built this way?"

Where the discussion may go into the code, the script points at `Game.install()`, which swaps the game's own functions for versions that talk to the window.

## Files

- `index.html`: the whole page. Arabic, right to left, standalone, with no build step and no dependencies.
