# JeepQTrack Device

This Android app is the onboard passenger counter for [JeepQTrack](https://github.com/andytechh/JeepQTrack), a defended capstone for the Donsol–Daraga jeepney terminal. It uses a camera and a project-trained YOLOv8 model to count passengers. The companion mobile app provides the commuter and staff interfaces.

## Processing flow

1. CameraX captures frames on the onboard Android device.
2. TensorFlow Lite runs the detector on the device using the configured model and labels.
3. The app uses detections to support passenger counting. A detection in one frame is distinct from a passenger count over time.

## Development setup

Open this repository in Android Studio and sync Gradle. The app targets devices running Android 8.0 (API 26) or later. Check the model and label assets and their paths in `Constants.kt` before running on a camera-equipped device. Grant camera permission when prompted.

For a functional check, compare the displayed count against a manually counted test sequence. Include an empty scene and a person who stays visible across several frames.

## Original detector

This project builds on [Surendramaran’s YOLOv8 TensorFlow Lite detector](https://github.com/surendramaran/YOLOv8-TfLite-Object-Detector). The upstream maintainer now develops [YOLO](https://github.com/surendramaran/YOLO). The links here credit the underlying detector and its original author.
