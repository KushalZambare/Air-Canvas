# Air Canvas - Draw in the Air with Hand Gestures

A real-time computer vision application that lets you draw on a virtual canvas using your index finger. Built with OpenCV and MediaPipe.

## Demo

Air Canvas tracks your hand movements and allows you to draw when your index finger is raised and middle finger is lowered. Clear the canvas with a key press or quit the application.

## Features

- 🖐️ **Hand Tracking**: Uses MediaPipe's hand landmark detection
- 🎨 **Air Drawing**: Draw by moving your index finger in the air
- 🧹 **Clear Canvas**: Press 'c' to reset your drawing
- 🎯 **Real-time Visualization**: See your hand landmarks and drawing simultaneously

## Requirements

- Python 3.7+
- OpenCV
- MediaPipe
- NumPy

## Installation

1. Clone this repository:
```bash
git clone https://github.com/yourusername/air-canvas.git
cd air-canvas
```

2. Install required packages:
```bash
pip install opencv-python mediapipe numpy
```

## Usage

1. Run the script:
```bash
python aircanvas.py
```

2. **Drawing Mode**: Raise your index finger while keeping your middle finger down
3. **Stop Drawing**: Raise both fingers or lower your index finger
4. **Clear Canvas**: Press 'c' key
5. **Quit**: Press 'q' key

## How It Works

- The webcam captures video frames in real-time
- MediaPipe detects hand landmarks and identifies finger positions
- When index fingertip (landmark 8) is above middle fingertip (landmark 12), drawing mode is activated
- The path of the index finger is drawn on a separate canvas layer
- The canvas is combined with the camera feed for augmented reality visualization

## Gesture Guide

| Gesture | Action |
|---------|--------|
| ☝️ Index finger up, middle finger down | Draw |
| ✌️ Both fingers up | Stop drawing |
| ✊ Fist or other gestures | No drawing |
| Press 'c' | Clear canvas |
| Press 'q' | Quit application |

## Customization

You can modify:
- Drawing color (change `draw_color` variable)
- Line thickness (adjust the `5` in `cv2.line()`)
- Hand detection confidence (modify `min_detection_confidence`)

## Troubleshooting

- **No camera feed**: Check if your webcam is connected and not used by another application
- **Poor hand detection**: Ensure good lighting and clear background
- **Laggy performance**: Reduce camera resolution or close other applications

## Acknowledgments

- MediaPipe for hand tracking solution
- OpenCV community for computer vision tools
