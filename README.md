# IoT Sound Classification System

An intelligent Internet of Things (IoT) system that uses machine learning to classify sounds and detect potentially hazardous audio events in real-time.

## Project Overview

![IoT System Architecture](iot.png)

This project combines Arduino-based sensor data collection with cloud-based audio processing and machine learning inference. The system monitors environmental sounds using TensorFlow's YAMNet model, processes the data through a Flask web interface, and stores results in Google Cloud Storage.

## Key Features

- **Real-time Sound Classification**: Uses YAMNet model for detecting and classifying audio events
- **IoT Hardware Integration**: Arduino-based data collection (embed.ino)
- **Cloud Storage**: Integrates with Google Cloud Storage and Firebase
- **Web Dashboard**: Flask-based interface for monitoring and visualization
- **Sensor Data Processing**: Collects and analyzes sensor readings
- **Warning System**: Triggers alerts based on detected audio events

## Technology Stack

- **Backend**: Python, Flask
- **Machine Learning**: TensorFlow, TensorFlow Hub (YAMNet)
- **Cloud**: Google Cloud Storage, Firebase
- **Hardware**: Arduino
- **Data Processing**: NumPy, SciPy
- **Events**: CloudEvents

## Project Structure

```
.
├── app.py              # Flask web application
├── main.py             # Cloud function for audio processing
├── service.py          # Background service for data monitoring
├── embed.ino           # Arduino sketch for IoT device
├── requirements.txt    # Python dependencies
├── downloaded_audios/  # Local audio and sensor data storage
├── static/             # Web assets
├── templates/          # HTML templates
├── iot.png             # System architecture diagram
└── README.md           # This file
```

## Getting Started

### Prerequisites

- Python 3.7+
- Arduino board
- Google Cloud project with Firebase Storage enabled

### Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up Google Cloud credentials:
```bash
export GOOGLE_CLOUD_PROJECT=your-project-id
```

3. For the web interface:
```bash
python app.py
```

## Documentation

For detailed information about this project, please refer to the [Project Report](IoT_Project_Report.pdf).

## System Workflow

1. **Data Collection**: Arduino collects environmental audio and sensor data
2. **Cloud Upload**: Data is sent to Firebase/GCS
3. **Processing**: YAMNet model classifies audio events
4. **Monitoring**: Flask dashboard displays results and triggers warnings
5. **Storage**: Results are saved in the `downloaded_audios` folder

## License

This project is part of an academic/research initiative.
