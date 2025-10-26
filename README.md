🖐️ Finger-Controlled Mouse Pointer

A Python-based computer vision project that allows you to control your mouse pointer using hand gestures through your webcam.
Powered by OpenCV, MediaPipe, and PyAutoGUI, this system detects your index fingertip to move the cursor and performs clicks when you pinch two fingers together.

🚀 Features

🎯 Real-time hand tracking using your webcam

🖱️ Mouse pointer control with index finger movement

👆 Left-click gesture by joining the thumb and index finger

⚡ Optimized for smoother and faster performance

🔒 No external hardware required — just your webcam

🧠 Tech Stack
Tool	Purpose
Python 3.11
	Programming language
OpenCV
	Video capture and frame processing
MediaPipe
	Hand landmark detection
PyAutoGUI
	Mouse control automation
⚙️ Installation
1️⃣ Clone the Repository
git clone https://github.com/yourusername/finger-controlled-mouse-pointer.git
cd finger-controlled-mouse-pointer

2️⃣ Create a Virtual Environment
python -m venv finger_env

3️⃣ Activate the Environment

Windows (PowerShell):

.\finger_env\Scripts\Activate.ps1

4️⃣ Install Dependencies
pip install opencv-python mediapipe pyautogui numpy

▶️ Usage

Run the Python script:

python finger_mouse.py


Move your index finger → cursor moves

Join thumb + index finger → performs a click

Press ESC → exit program

🧩 How It Works

The webcam captures video frames.

MediaPipe detects hand landmarks (fingertips, joints).

The index fingertip coordinates are mapped to your screen size.

PyAutoGUI moves the mouse pointer to match your hand movement.

A “pinch” gesture triggers a click event.

⚡ Performance Tips

Use good lighting for better hand detection.

Lower webcam resolution for smoother tracking.

Keep your hand in front of the camera within frame bounds.

🧑‍💻 Author

Your Name
GitHub: @codebyjanvi
