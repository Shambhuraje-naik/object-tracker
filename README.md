# object-tracker
Used cv2 to take an input video and add polygons around it and give them labels.


# YOLOv8 + MediaPipe Full-Body Pose & Object Tracker

A computer vision pipeline that processes video frame-by-frame by combining **YOLOv8** real-time object detection with **MediaPipe Pose** high-accuracy skeletal landmark tracking, rendering both bounding-box detections and custom full-body wireframe overlays into an output video.

## What It Does
- **Object Detection (YOLOv8):** Uses the `yolov8n.pt` model via Ultralytics to detect and draw bounding boxes around objects in every frame.
- **Full-Body Pose Estimation (MediaPipe):** Runs `MediaPipe Pose` (`model_complexity=2` with landmark smoothing) to detect 33 body landmarks per frame.
- **Custom Skeletal Overlay:** Draws clean white pose landmarks along with custom extra bone/joint connections (eyes, shoulders, arms, torso, hips, legs, and feet) directly onto the annotated video.
- **Video Pipeline (OpenCV):** Reads input video metadata (`width`, `height`, `FPS`), processes frames sequentially, and exports the annotated result as an `.mp4` file.

## Tech Stack
- **Python**
- **OpenCV** (`cv2`) — video I/O, color-space conversion (`BGR` → `RGB`), and custom line/overlay rendering
- **Ultralytics YOLOv8** (`yolov8n.pt`) — real-time object detection
- **MediaPipe Pose** — high-accuracy human pose & landmark estimation

## How to Run
1. Install dependencies:
   ```bash
   pip install opencv-python mediapipe ultralytics


OUTPUT: <img width="703" height="641" alt="Screenshot 2026-12-30 110643" src="https://github.com/user-attachments/assets/18c0f6a8-daf5-4e70-a061-cd09f54841ff" />
