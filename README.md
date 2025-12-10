# SpaceMedAI v3.0  
**Fully Autonomous Deep Space Medical System** – A realistic simulation of an AI medical officer for long-duration spaceflight (Mars missions, lunar base, deep-space habitat)

![SpaceMedAI](https://img.shields.io/badge/SpaceMedAI-v3.0-00ff88?style=for-the-badge&logo=rocket&logoColor=white)  
![Python](https://img.shields.io/badge/Python-3.9%2B-blue) ![License](https://img.shields.io/badge/License-MIT-yellow) ![Status](https://img.shields.io/badge/Status-Simulation%20Ready-success)



## Features

- Real-time synthetic vital signs for 3 crew members (HR, SpO₂, radiation dose, suit pressure, CO₂)
- LSTM + Isolation Forest hybrid diagnostic engine (Normal / Radiation / Cardiac / Dehydration / Microgravity / Unknown Anomaly)
- NOAA Space Weather Prediction Center integration – automatic solar proton event (SPE) detection and radiation protocol
- Simple pharmacokinetics engine (drug half-life & concentration tracking)
- Local LLM (Phi-3-mini-4k-instruct) for voice intent recognition – works offline
- Full voice I/O (speech recognition + text-to-speech)
- EVA mode with realistic physiological shifts
- Live Plotly Dash dashboard with dark theme
- Critical sound & voice alerts
- Emergency protocols (chest pain, cardiac event → auto-adrenaline + defibrillator prep.

## Quick Start

```bash
# 1. Clone or download this file
# 2. Create virtual environment (recommended)
python -m venv spacemedai
source spacemedai/bin/activate    # Linux/Mac
# or spacemedai\Scripts\activate   # Windows

# 3. Install dependencies
pip install dash plotly numpy tensorflow scikit-learn transformers torch speechrecognition pyttsx3 pyaudio requests nltk

# Note: pyaudio can be tricky on some systems
# Windows:   pip install pipwin && pipwin install pyaudio
# macOS:     brew install portaudio && pip install pyaudio
# Linux:     sudo apt-get install portaudio19-dev && pip install pyaudio

# 4. Run
python SpaceMedAI v3.0
python SpaceMedAIv3.py
```

After launch you will see:

```
Dashboard → http://127.0.0.1:8050
Voice interface active. Say 'status', 'EVA start', 'chest pain', etc.
```

Open the dashboard in your browser and start talking to the AI!

## Voice Commands (examples)

| Spoken phrase                          | Action                                                                 |
|----------------------------------------|------------------------------------------------------------------------|
| “Status” / “How am I?” / “Vitals”      | Reads current vitals for all crew                                      |
| “Alice EVA start”                      | Puts Commander Alice Chen into EVA mode (suit pressure drops, HR up)   |
| “EVA end”                              | Ends EVA for the last astronaut who started one                        |
| “I have chest pain” / “Can’t breathe”  | Triggers emergency protocol + deploys medical kit                      |
| “Help” / “Emergency”                   | Same as above                                                          |

## Dashboard

- Top graph: Heart rate (left axis) & blood oxygen (right axis) for all crew
- Bottom graph: Real-time radiation exposure
- Red alert panel with timestamped critical events

## Project Structure

```
SpaceMedAIv3.py          ← single-file complete application
spacemed_lstm.h5         ← auto-generated LSTM weights (created on first run)
README.md                ← this file
```

## Requirements

- Python 3.9+
- Working microphone (for voice commands)
- Internet connection on first run (downloads Phi-3-mini ~2.7 GB and trains LSTM if weights missing)
- Afterwards runs 100% offline (except optional NOAA SPE polling)

## Limitations & Notes

- This is a high-fidelity simulation / educational demo, not a certified medical device.
- The diagnostic model is trained only on synthetic data matching published space physiology papers.
- Voice recognition uses Google’s free API by default (speech_recognition). For true offline use replace with Whisper.cpp or Vosk.
- Phi-3-mini runs comfortably on modern laptops (4–8 GB VRAM recommended for fastest inference).

## Future Ideas (contributions welcome!)

- Add 3D bioprinting queue simulation
- Integrate real wearable data (Polar, Apple Watch, custom BLE sensors)
- AR glasses overlay mode
- Multi-language voice support
- Full offline speech recognition (Whisper)

## License

MIT License – feel free to use, modify, and deploy on actual analog missions (Astronauts on NEEMO, HERA, CHAPEA, etc. have already expressed interest!).

## Credits

Created byJames Squire 
Inspired by NASA’s Human Research Program, ESA’s Space Medicine Team, and the dream of keeping humans alive and healthy on Mars.

**“In space, no one can hear you scream… but SpaceMedAI will hear you and respond.”**

Clear skies and safe travels, crew! 
