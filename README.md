Hand Gesture-Based Virtual Mouse Controller
This project transforms your hand movements and gestures into a virtual mouse, allowing you to control your computer using a webcam. It uses MediaPipe for hand tracking and PyAutoGUI to simulate mouse actions.

🚀 Features

Cursor Movement: Move your hand to control the on-screen cursor.


Clicking: Perform left-clicks, right-clicks, and double-clicks with specific hand gestures.


Scrolling: Scroll up and down on web pages and documents.


Zooming: Zoom in and out using a pinching gesture.


Dragging: Drag and drop items by clenching your fist.

🛠️ Installation
Prerequisites
Python 3.6 or higher is required.

A webcam is necessary to use this application.

Step 1: Clone the Repository
Bash

git clone <repository_url>
cd <repository_name>
Step 2: Install Dependencies
All required libraries are listed in requirements.txt. Install them using pip:

Bash

pip install -r requirements.txt

opencv-python: Used for accessing the webcam and processing video frames.


mediapipe: A Google framework for hand tracking and landmark detection.


pyautogui: Used to programmatically control the mouse and keyboard.
