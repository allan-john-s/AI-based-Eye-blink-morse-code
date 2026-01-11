# WinkCode

Eye blink to text converter using Morse code.

## What It Does

WinkCode detects your eye blinks through your webcam and converts them into text using Morse code patterns. Short blinks = dots, long blinks = dashes.

## Where It's Helpful

- **Accessibility**: Allows hands-free text input for people with limited mobility
- **Silent Communication**: Send messages without speaking or typing
- **Assistive Technology**: Can be integrated into eye-tracking systems for disabled users
- **Emergency Situations**: Communicate when speech or hands are unavailable
- **Privacy**: Type passwords or sensitive information without keyboard logging

## Quick Start

```bash
pip install -r requirements.txt
python blink_morse.py
```

Requires `shape_predictor_68_face_landmarks.dat` model file (download from dlib.net).

## How to Use

- **Short blink** → dot (.)
- **Long blink** → dash (-)
- **Pause** → next character
- Press **'q'** to quit

**Example**: Blink short-short-short for letter "S" (...)

## Technology

Uses dlib's facial landmark detection model and OpenCV for real-time blink tracking.
