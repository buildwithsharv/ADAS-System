# ADAS-System

Computer-vision prototype for Advanced Driver Assistance Systems (ADAS), exploring road-scene analysis using Python, OpenCV, NumPy, PyTorch, YOLOv8 and ByteTrack.

## Project status

**Public repository: documentation only.** The current branch contains this README, a license and a Git ignore file. The prototype scripts, dependency file, example videos and output images previously described here have not been committed to this repository. The project is therefore not currently runnable from this public checkout, and performance and safety claims are not independently verified here.

## Project scope

The prototype documentation covers the following capabilities and experiments:

- Road-scene image and video processing
- Vehicle and pedestrian detection with YOLOv8
- Multi-object tracking with ByteTrack and vehicle counting
- Approximate distance estimation and forward-collision warning concepts
- Lane detection
- Output-video recording and FPS monitoring

These are the documented project scope, not a claim that all features are available or validated in the current public repository.

## Technology stack

| Technology | Intended role |
| --- | --- |
| Python | Application development |
| OpenCV | Image and video processing |
| NumPy | Numerical computation |
| PyTorch / YOLOv8 | Deep-learning object detection |
| ByteTrack | Multi-object tracking |

## Repository structure

```text
ADAS-System/
├── .gitignore
├── LICENSE
└── README.md
```

Clone the current repository:

```bash
git clone https://github.com/buildwithsharv/ADAS-System.git
cd ADAS-System
```

Installation and execution instructions will be added with the actual source and dependency files.

## Next steps

1. Publish the source code and reproducible dependencies.
2. Add representative, shareable test footage and example outputs.
3. Record measured FPS, detection/tracking results, distance-estimation error and known limitations.
4. Explore lane-departure warnings, speed estimation, time-to-collision, traffic-sign and traffic-light recognition, blind-spot detection, sensor fusion, bird's-eye-view and ROS 2 integration.

This is an educational computer-vision project, not a production-ready or safety-validated driver-assistance system.

## Author

**Sharvaesh Yuvaraj** — Electronics and Instrumentation Engineering student, interested in robotics, autonomous systems, embedded systems and computer vision.

[GitHub portfolio](https://github.com/buildwithsharv)

## License

See [LICENSE](LICENSE).
