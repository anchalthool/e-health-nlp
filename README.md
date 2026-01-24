# IoT Health Monitoring with Voice Recognized Prescription

A healthcare NLP + web application prototype focused on converting medical and voice inputs into structured, human-readable outputs using a simple Flask interface.

---

## What this project does

- Provides a Flask-based web interface for healthcare NLP workflows  
- Processes prescription / medical text and voice inputs  
- Includes a demo audio file for testing  
- Designed as an academic and portfolio prototype  

> Disclaimer: This project is for educational purposes only and is not intended for real clinical use.

---

## Tech Stack

- Python  
- Flask  
- HTML / CSS (Flask templates)  

---

## Project Structure

```
.
├── app.py                 # Flask entrypoint
├── requirements.txt       # Python dependencies
├── templates/             # HTML templates
├── static/                # Frontend assets
├── VoicePrescrip/         # Core voice/prescription module
├── user/                  # User-related components
├── v1/                    # Versioned components
├── audio.wav              # Sample audio file
└── Ram.docx               # Notes / documentation
```

---

## Setup Instructions

### 1. Clone the repository
```bash
git https://github.com/anchalthool/iot-health-monitoring-with-voice-recognized-prescription.git
cd e-health-nlp
```

### 2. Create virtual environment
```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the application
```bash
python app.py
```

Open in browser:
```
http://127.0.0.1:5000/
```

---

## Usage

1. Open the web interface  
2. Provide text or audio input  
3. Submit and view processed medical output  

---

## Future Improvements

- Add REST API endpoints  
- Add Docker support  
- Add logging and monitoring  
- Add evaluation metrics  

---

## License

This project is open for educational and portfolio use.

