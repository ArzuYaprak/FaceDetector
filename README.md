# Face Detection and Emotion Analysis

Webcam experiments for face capture, LBPH face recognition and DeepFace emotion classification.

**Türkçe:** Kameradan yüz kaydetme, LBPH ile kişi tanıma ve DeepFace ile duygu sınıflandırma deneyleri.

## Technology

Python · OpenCV contrib · NumPy · DeepFace

## What it demonstrates

- Capture a single detected face and save a labeled image under `faces/`.
- Train an LBPH recognizer from local labeled images at startup.
- Display predicted identity or an unknown label on webcam frames.
- Run a separate DeepFace emotion analysis view from a terminal menu.

## Getting started

Run from the repository root with Python 3.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux: source .venv/bin/activate
python -m pip install numpy opencv-contrib-python deepface
python main.py
```

A working webcam and GUI display are required. In the menu, capture training faces before starting identity recognition. Press **Space** to save a face and **Q** to close a camera window. Model weights may be downloaded on first DeepFace use. The identity mode requires `cv2.face`, provided by the contrib OpenCV build.

## Code map

- [`main.py`](<main.py>): menu and subprocess launcher
- [`recognize.py`](<recognize.py>): face image capture
- [`name.py`](<name.py>): LBPH training and recognition
- [`emotion.py`](<emotion.py>): DeepFace emotion predictions

## Current scope

This is an experimental desktop project. Its label predictions are not a validated identity or emotion assessment. Recognition quality depends on the locally captured images; no benchmark accuracy is included. Recorded images remain in the local `faces/` directory.
