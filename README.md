# SoC'26
# Gesture Controlled Video Game

## Project Overview

This project implements a gesture-controlled version of the classic Snake game using computer vision. Hand gestures captured through a webcam are recognized in real time using the MediaPipe Hand Landmarker model, and the detected gestures are used to control the movement of the snake in the game.

The project demonstrates the integration of computer vision with game development by combining MediaPipe Tasks, OpenCV, and Pygame.

## Features

* Real-time hand gesture recognition using a webcam
* Gesture-based control of snake movement
* Dynamic game speed that increases with score
* Pause and resume functionality using gestures
* High score tracking during a game session
* Live gesture feedback window for debugging and visualization

## Technologies Used

* Python
* OpenCV
* MediaPipe Tasks API
* Pygame

## Project Files

```text
.
├── video game.py                  # Main game program
├── hand_landmarker.task      # MediaPipe Hand Landmarker model
└── README.md
```

## Installation

1. Ensure Python 3.10 or later is installed.

2. Install the required Python packages:

```bash
pip install opencv-python mediapipe pygame
```

3. Download the MediaPipe Hand Landmarker model (`hand_landmarker.task`) and place it in the project directory alongside `video game.py`.

## Running the Project

Execute the following command from the project directory:

```bash
python video game.py
```

Two windows will appear:

* **Gesture Controlled Snake** – the game interface.
* **Vision Tracking Feedback** – displays the webcam feed along with the detected gesture.

Press **Q** while the webcam window is selected to terminate the program.

## Gesture Controls

| Gesture              | Action                                   |
| -------------------- | ---------------------------------------- |
| ✊ Fist               | Start the game / Restart after Game Over |
| ☝️ Point Up          | Move Up                                  |
| 👇 Point Down        | Move Down                                |
| 👈 Point Left        | Move Left                                |
| 👉 Point Right       | Move Right                               |
| ✋ Open Palm          | Pause the game                           |
| Any Pointing Gesture | Resume the game                          |

## Notes

* The application is designed to work with a single hand visible to the webcam.
* Good lighting and a clear background improve gesture recognition accuracy.
* The `hand_landmarker.task` model file must be present in the project directory before running the program.
