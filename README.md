# Jarvis Voice Assistant (Python)

A simple voice-controlled desktop assistant built in Python. It can greet you, listen to voice commands, speak responses, search Wikipedia, open common websites (Google, YouTube, WhatsApp), search YouTube videos, search Google, tell the time, and shut down the computer on confirmation.

## Features
- Voice input using your microphone (SpeechRecognition + Google Speech API)
- Text-to-speech responses (pyttsx3)
- Wikipedia search + summary
- Open websites:
  - Google
  - YouTube
  - WhatsApp Web
- Search on YouTube (opens the top result)
- Search on Google
- Tell current time
- Shutdown PC with confirmation
- Fun commands: jokes, small responses

## Tech Stack / Libraries
- Python 3.x
- `pyttsx3` (offline text-to-speech)
- `SpeechRecognition` (speech-to-text)
- `pyaudio` (microphone/audio stream)
- `wikipedia` (Wikipedia summaries)
- `youtube-search` (YouTube search results)
- built-in: `datetime`, `os`, `webbrowser`

## Project Structure (suggested)
jarvis-voice-assistant/
├─ main.py
├─ README.md
└─ requirements.txt


## Setup Instructions (Windows)

### 1. Create and activate a virtual environment (recommended)
```bash
python -m venv venv
venv\Scripts\activate


pip install pyttsx3 SpeechRecognition wikipedia youtube-search pyaudio
pip install pipwin
pipwin install pyaudio


python main.py
'''


How to Use (Example Commands)

Say any of these:

"wikipedia Albert Einstein" → reads a short Wikipedia summary
"time" → tells the current time
"open google"
"open youtube"
"open whatsapp"
"search python tutorial on youtube"
"search data scientist jobs in google"
"tell joke"
"shutdown" / "power off" → asks “yes or no” before shutting down
"quit" / "exit" / "stop" → closes Jarvis


Improvements You Can Add

Fix YouTube open URL formatting
Add command parsing with a cleaner command router (dictionary/handlers)
Add error handling when microphone is not available
Add "wake word" (e.g., only respond after hearing “Jarvis”)
Add logging to track commands and failures
Add configuration file (rate, voice, language, etc.)

License

MIT (or choose your preferred license)

If you want, paste your file name (e.g., `jarvis.py` vs `main.py`) and I’ll adjust the README + generate a matching `requirements.txt` content too.
