# Smart Attendance System Using Face Recognition

A Python desktop application that automates student attendance using face detection and recognition. The project was developed as an academic project and combines a Tkinter interface, image capture, model training, MongoDB records, and CSV exports.

## What it does

- Enrol students and capture face images through the desktop interface.
- Organise captured images by student.
- Train a face-recognition classifier from the collected dataset.
- Select a class/lecture and run face recognition to record attendance.
- Store attendance records in MongoDB and CSV files.

The original implementation documents English and Hindi lecture groups. The original project notes report approximately 85% accuracy under its test conditions and note that lighting affects results; this should not be treated as a general performance guarantee.

## Technology

- Python 3
- Tkinter for the desktop UI
- OpenCV for camera input and face detection
- FaceNet/Keras model artifacts for face embeddings
- TensorFlow/Keras for model training
- MongoDB and PyMongo for student/attendance records
- Pandas and CSV for data export

## Project workflow

1. **Enrolment:** enter student details and capture face images.
2. **Dataset preparation:** organise the captured images and student records.
3. **Training:** train the classifier using the enrolled students' images.
4. **Attendance:** choose the lecture and run the recognition window.
5. **Storage:** review the attendance records saved to MongoDB and CSV.

## Getting started

The project depends on model files, a working camera, MongoDB, and the packages listed in the repository's Requirements folder. Set up those prerequisites for your operating system before launching the Tkinter application.

Run the desktop interface from the project directory:

```bash
python UI.py
```

Follow the in-app enrolment and training flow before attempting to take attendance. Keep student roll numbers unique and follow the ordering assumptions documented by the original implementation.

## Repository notes

- This is a desktop application, not a hosted web service.
- Recognition quality depends on camera quality, lighting, training data, and the environment.
- Face data is sensitive personal information. Use only with informed consent, restrict access to stored images and records, and follow applicable privacy requirements.
- The original project uses fixed thresholds and class assumptions; review these before using the system beyond a controlled demonstration.
- No current automated test suite or reproducible environment setup is included yet.

## Possible next steps

- Add a pinned dependency file and environment setup guide.
- Add tests for enrolment, data storage, and attendance logic.
- Replace hard-coded thresholds with configurable settings.
- Add secure handling and retention controls for biometric data.
