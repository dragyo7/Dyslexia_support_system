# Dyslexia Support Platform

A small local web app with everyday helpers for people with dyslexia: read text aloud, turn speech into text, and get spoken medicine reminders.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-backend-000000?logo=flask&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)

## Features

| Tool | What it does |
|---|---|
| **Text to speech** | Type or paste text and hear it read aloud (Google Text-to-Speech). |
| **Speech to text** | Speak into the microphone and get the words back as text. |
| **Medicine reminders** | Add a medicine and a time; at that time you get a desktop notification and a spoken reminder. |

## Tech stack

- **Backend:** Python, Flask, Flask-CORS
- **Speech:** gTTS (text to speech), SpeechRecognition with the Google recognizer (speech to text)
- **Notifications:** plyer (desktop notifications), playsound (audio)
- **Frontend:** a single `index.html` styled with Tailwind CSS (CDN), calling the backend with `fetch`

## Run it locally

Needs Python 3, a microphone and an internet connection (both speech services are online).

```bash
pip install -r requirements.txt
python backend.py          # starts the API on http://localhost:5000
```

Then open `index.html` in your browser.

> On Windows, `pyaudio` sometimes needs a prebuilt wheel: `pip install pipwin && pipwin install pyaudio`.

## API

| Method | Endpoint | Body | Returns |
|---|---|---|---|
| `POST` | `/speak` | `{"text": "..."}` | Speaks the text on the server machine |
| `GET` | `/listen` | — | `{"spoken": "..."}` after up to 5 s of listening |
| `GET` | `/reminders` | — | List of saved reminders |
| `POST` | `/reminders` | `{"name": "...", "time": "HH:MM"}` | Saves a reminder |

Reminders are stored in `med_schedule.json`; a background thread checks them every 30 seconds.

## Project structure

```
backend.py          Flask API, speech helpers and the reminder loop
index.html          UI (text to speech, speech to text, reminders)
med_schedule.json   saved reminders
requirements.txt    Python dependencies
```

## Known limitations

- Reminder times must be in 24-hour `HH:MM` format (for example `14:30`). Entries like `10:50 AM` never trigger.
- The reminder loop is started twice in `backend.py`, so a reminder can fire twice.
- Audio plays on the machine running the backend, so the app is meant for local, single-user use.
- `script.js` and `styles.css` are empty; all frontend code lives inside `index.html`.

## Credits

Original project by [yugakale04](https://github.com/yugakale04/Dyslexia_support_system). This is a fork kept by [Abhyudaya Aware](https://github.com/dragyo7), who wrote this README.
