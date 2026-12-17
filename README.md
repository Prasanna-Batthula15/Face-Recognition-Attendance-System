
# Face Recognition Attendance System

## About the Project
The Face Recognition Attendance System is a Python-based application that automatically identifies students using facial recognition technology and records their attendance with date and time. It reduces manual work, saves time, and improves attendance accuracy.

## Technologies Used
- Python
- OpenCV
- Face Recognition
- CSV

## Features
- Face detection using webcam.
- Automatic face recognition.
- Attendance marking.
- Date and time recording.
- Attendance stored in CSV file.

## Project Structure
Face_Recognition_Attendance/
- main.py
- student.jpg
- attendance.csv
- README.md

## Installation

Install the required libraries:

```bash
pip install opencv-python
pip install face-recognition
```

## How to Run

1. Download or clone the project.
2. Add the registered student's image as student.jpg.
3. Open the project folder in VS Code.
4. Run the following command:

```bash
python main.py
```

5. Allow webcam access.
6. The system recognizes the student and records attendance.

## Output
Attendance is stored in attendance.csv with:
- Student Name
- Date
- Time

## Future Enhancements
- Multiple student registration.
- Database integration.
- Admin login.
- Attendance report generation.
- Web-based dashboard.

## Author
Batthula Lakshmi Prasanna

## License
This project is developed for educational purposes.
