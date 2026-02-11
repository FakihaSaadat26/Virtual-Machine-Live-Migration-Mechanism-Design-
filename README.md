📌 Overview

This project uses OpenCV’s Haar Cascade classifier to detect human faces in real-time using a webcam. Detected faces are highlighted with a bounding box.

⚙️ Requirements

Python 3.x

OpenCV

Install OpenCV:

pip install opencv-python

▶️ How to Run
python code.py


Press q to exit the webcam window.

🧠 How It Works

Loads the pre-trained Haar Cascade model for frontal face detection.

Captures live video from the default webcam.

Converts each frame to grayscale.

Detects faces using detectMultiScale().

Draws rectangles around detected faces.

📂 File Structure
face_recognition/
│── code.py

🛑 Exit

Press q to stop the program.