# British Voice AI Assistant

A lightweight, browser-based voice assistant demo that listens to your voice, sends your prompt to Gemini, and speaks back a short response in a British voice.

The app is intentionally simple and self-contained: the full UI and logic live in a single `index.html` file, making it easy to run locally or host as a static page.

## What this application is

This project is a front-end voice-to-voice prototype built with:

- **Web Speech API** for microphone input and speech recognition (`en-GB`)
- **Gemini 2.5 Flash** for text response generation
- **Gemini TTS** for spoken audio playback (Algieba voice)
- **Tailwind CSS** for a clean, mobile-friendly interface

## Build / Run Instructions

No build step is required.

1. Clone this repository.
2. Open `index.html`.
3. Set your Gemini API key in this line:

   ```js
   const apiKey = "";
   ```

4. Open `index.html` in Chrome or Edge.
5. Allow microphone access when prompted.

> Note: This app depends on browser speech APIs, so Chrome/Edge provide the most reliable experience.

## Basic Controls

- **TAP TO SPEAK**: Starts listening for your voice input.
- **LISTENING...**: The app is capturing speech.
- **THINKING...**: The app is waiting for Gemini text + audio responses.
- **SPEAKING...**: The assistant is playing generated speech.
- **Listen Again**: Replays the most recent generated response.

If microphone capture fails, the app now shows inline guidance for common cases (permissions blocked, no speech detected, or no input device found).

## Roadmap

- Add configurable assistant personalities and prompt presets.
- Add visible error states for missing API key and API/network failures.
- Move API calls behind a small backend service to avoid exposing keys in client code.
- Add conversation history and optional transcript export.
- Add lightweight automated checks for core UI states.

## Notes

- Requires internet access for Gemini requests.
- Requires microphone permissions.
- If mic detection fails, confirm OS/browser microphone permissions and active input device.
- Audio autoplay policies may vary by browser/device.
