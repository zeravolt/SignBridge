# SignBridge
# SignBridge 
### Breaking Communication Barriers with AI

SignBridge is an AI-powered sign language translation application that aims to bridge the communication gap between deaf or hard-of-hearing individuals and people who do not understand sign language.

Using a device's camera, SignBridge detects and recognizes sign language gestures and converts them into text and speech in the user's preferred language.

##  Key Features

- **Real-Time Sign Recognition:** Uses a camera to detect and recognize sign language gestures.
- **Sign-to-Text Conversion:** Converts recognized gestures into readable text.
- **Text-to-Speech:** Converts translated text into spoken audio.
- **Multi-Language Translation:** Translates recognized text into languages such as English and Hindi.
- **Text-to-Sign:** Displays corresponding sign language demonstrations for entered text.
- **Learning Mode:** Helps users practice and learn common sign language gestures.

##  Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Tailwind CSS |
| Backend | Python, FastAPI |
| Computer Vision | OpenCV, MediaPipe |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Translation | Gemini API |
| Text-to-Speech | Web Speech API |
| Database | SQLite |
| Version Control | Git, GitHub |

## How It Works

1. The user shows a sign gesture in front of their device's camera.
2. MediaPipe detects hand and body landmarks.
3. OpenCV processes the camera input.
4. A trained machine learning model classifies the sign.
5. The recognized signs are converted into text.
6. The translation system converts the text into the selected language.
7. The Web Speech API converts the translated text into voice output.

## System Architecture

```text
       User / Camera
             |
             v
      React Frontend
             |
             v
       Python FastAPI
             |
             v
      OpenCV + MediaPipe
             |
             v
      ML Recognition Model
             |
             v
       Recognized Text
             |
             v
        Gemini API
       (Translation)
             |
             v
       Text-to-Speech
             |
             v
        Voice Output
```

## Project Structure

```text
SignBridge/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.jsx
│   └── package.json
│
├── backend/
│   ├── models/
│   ├── dataset/
│   ├── app/
│   │   ├── main.py
│   │   ├── recognition.py
│   │   └── translation.py
│   └── requirements.txt
│
├── README.md
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SignBridge
```

### 2. Set up the frontend

```bash
cd frontend
npm install
npm run dev
```

### 3. Set up the backend

Open another terminal:

```bash
cd backend
python -m venv venv
```

Activate the environment:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

## Project Goals

- Make communication more accessible and inclusive.
- Reduce communication barriers between sign language users and non-signers.
- Provide real-time sign language recognition.
- Support multilingual communication.
- Promote awareness and learning of sign language.

## Future Improvements

- Support for a larger vocabulary of Indian Sign Language (ISL).
- Recognition of continuous sign language sentences.
- Improved facial expression and body movement recognition.
- Mobile application support.
- Offline sign language recognition.
- Support for additional regional and international languages.

##  Current Scope

The initial version focuses on recognizing a limited vocabulary of selected Indian Sign Language gestures. Full sign language translation requires understanding hand movements, facial expressions, body posture, grammar, and context.

## Contributors

It is an open-source project 

##  License

This project is intended for educational and research purposes.
