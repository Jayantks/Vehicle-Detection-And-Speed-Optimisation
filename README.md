# Vehicle Detection and Speed Estimation

A Python-based computer vision application that detects vehicles in a video stream, tracks them across frames, and estimates their speeds in real-time.

## Features

- **Vehicle Detection**: Uses a Haar Cascade Classifier specifically trained for vehicle/car detection.
- **Multi-Object Tracking**: Utilizes `dlib`'s correlation tracker to follow vehicles smoothly across frames, matching new detections to existing tracks.
- **Speed Estimation**: Calculates vehicle speed in km/hr using Euclidean pixel displacement, conversion to meters based on Pixels Per Meter (PPM) scaling, and frame rate.
- **Progress Visualization**: Shows processing progress in the terminal using `tqdm`.
- **Customizable Inputs**: Command-line arguments allow overriding default paths for Haar cascade, input video, and output files.

---

## Technical Details

1. **Detection**: Vehicle coordinates `(x, y, w, h)` are detected every 10 frames to avoid high CPU overhead.
2. **Tracking**: In the intermediate frames, `dlib.correlation_tracker` is used to update the boundaries of each active vehicle.
3. **Speed Formula**:
   $$\text{Distance (pixels)} = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$$
   $$\text{Distance (meters)} = \frac{\text{Distance (pixels)}}{\text{PPM (8.8)}}$$
   $$\text{Speed (km/hr)} = \text{Distance (meters)} \times \text{FPS (18)} \times 3.6$$

---

## Installation & Setup

### Prerequisites

Make sure you have Python 3.8+ installed.

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd vehicle-detection-speed-estimation
```

### 2. Set up a virtual environment (Recommended)

On Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

On macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note**: Installing `dlib` may require CMake and C++ Build Tools on your machine.
> - On Windows, you can install the C++ Build Tools via [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/).
> - On macOS, run `brew install cmake`.

---

## Usage

Place your input video (e.g., `cars.mp4`) and Haar cascade (e.g., `myhaar.xml`) in the directory. Then run:

```bash
python jayant_vehicle_project.py --cascade myhaar.xml --video cars.mp4 --output output_video_cars.avi
```

### Command Line Arguments

| Argument | Type | Default | Description |
|---|---|---|---|
| `--cascade` | `str` | `myhaar.xml` | Path to the Haar cascade XML classifier file |
| `--video` | `str` | `cars.mp4` | Path to the input video file |
| `--output` | `str` | `output_video_cars.avi` | Path to save the processed output video |

---

## License

This project is licensed under the MIT License.
