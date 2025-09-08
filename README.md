Real-Time Object Detection with YOLOS and Webcam
This project provides a Python script for performing real-time object detection using a standard webcam. It leverages the power of the pre-trained YOLOS (You Only Look at One Sequence) model from the Hugging Face Transformers library to identify and label objects in a live video feed.

!
(This is an example of what the output looks like)

🚀 Features
Live Detection: Performs object detection in real-time on a video stream from your webcam.

Powerful Model: Utilizes the hustvl/yolos-small pre-trained model, a transformer-based object detector.

Smart Filtering: Filters out weak detections using a confidence threshold to reduce noise.

Clean Output: Applies Non-Maximum Suppression (NMS) to eliminate redundant, overlapping bounding boxes for the same object.

Clear Visualization: Draws bounding boxes and class labels with confidence scores directly onto the video stream.

🛠️ Tech Stack
PyTorch: The core deep learning framework.

Hugging Face Transformers: For easy access to the pre-trained YOLOS model.

OpenCV (cv2): For capturing and displaying the webcam feed.

Pillow (PIL): For image manipulation and conversion.

⚙️ Setup and Installation
Follow these steps to get the project running on your local machine.

1. Prerequisites
Python 3.7 or newer.

A webcam connected to your computer.

2. Clone the Repository
First, clone this repository to your local machine (or simply download the script).

git clone [https://github.com/](https://github.com/)[YOUR-USERNAME]/[YOUR-REPOSITORY-NAME].git
cd [YOUR-REPOSITORY-NAME]

3. Install Dependencies
It's recommended to use a virtual environment. Create one and then install the required libraries using the provided requirements.txt file.

Create a requirements.txt file with the following content:

torch
torchvision
transformers
opencv-python
Pillow

Now, install the packages from your terminal:

pip install -r requirements.txt

(Note: The first time you run the script, it will download the YOLOS model, which may take a few minutes depending on your internet connection.)

▶️ How to Run
Once the setup is complete, run the main script from your terminal:

python camera.py

(Replace camera.py with the actual name of your Python script).

A window will appear showing your webcam feed. Objects detected by the model will be enclosed in green bounding boxes with their corresponding labels.

To stop the application, make sure the video window is active and press the q key on your keyboard.

🙏 Acknowledgments
This project relies on the powerful and easy-to-use libraries from Hugging Face.

The object detection model, yolos-small, was developed by the team at hustvl
