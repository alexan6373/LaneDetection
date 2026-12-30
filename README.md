# Lane Detecting using Sliding Windows in Python with OpenCV
This project uses the cv2 library in Python to do lane detection in a video. This project followed this video [tutorial](https://www.youtube.com/watch?v=ApYo6tXcjjQ). Here is the general outline of the project.

1. Capture independent frames of the video
2. Select points to narrow our processing to only the section of the video containing the road
3. Stretch this setion to a rectangular sreen
4. Detect lanes using color saturation and brightness. Lane markers are converted to white against a black background
5. Use a histogram to detect the lanes by checking for high levels white pixels
6. Use a sliding window algorithm to draw multiple boxes to indicate where the lanes are

# Installation and usage

Install Python 3 with pip, then open a terminal in the folder containing both `lanedetection.py` and `LaneVideo.mp4`. Run the commands for your operating system to create a virtual environment, install OpenCV and NumPy, and start playback.

## macOS and Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install opencv-python numpy
python lanedetection.py
```

## Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install opencv-python numpy
python lanedetection.py
```