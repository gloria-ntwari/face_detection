# **Face Detection & Recognition Dataset Generator**

This project is a simple Python-based face detection system using
**OpenCV** and **MediaPipe**.\
It allows you to:

-   **Capture face images** from your webcam and save them into a
    dataset folder.
-   **Train** a face recognition model.
-   **Predict/recognize** faces in real time.

This repository contains three main Python files:\
`capture.py`, `train.py`, and `predict.py`.

------------------------------------------------------------------------

## **📁 Project Structure**

    ├── capture.py    # Captures face images and saves them to dataset/<name>/
    ├── train.py      # Trains the face recognition model (coming soon)
    ├── predict.py    # Predicts / recognizes faces using the trained model
    └── dataset/      # Automatically created to store captured images

------------------------------------------------------------------------

## **📸 capture.py (Face Capture Tool)**

This script uses **MediaPipe FaceMesh** to detect a face in the webcam,
draw a bounding box, and save cropped face images into a folder named
after the user's input.

**Features:** - Detects a single face. - Automatically crops and saves
face images. - Press **Q** to stop capturing.

------------------------------------------------------------------------

## **🔧 Requirements**

Install dependencies:

``` bash
pip install opencv-python mediapipe
```

------------------------------------------------------------------------

## **🚀 How to Use**

### **1. Capture Face Images**

``` bash
python capture.py
```

You will be asked to enter your name.\
The script then saves face images inside:

    dataset/<your_name>/

Press **Q** to exit.

------------------------------------------------------------------------

### **2. Train the Model**

``` bash
python train.py
```

------------------------------------------------------------------------

### **3. Recognize Faces**

``` bash
python predict.py
```

------------------------------------------------------------------------

## **📝 Example Output**

    Enter your name: Gloria
    Saved 120 images to dataset/Gloria