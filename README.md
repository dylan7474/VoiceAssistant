British Voice AI Assistant

A sleek, responsive web application that provides a seamless voice-to-voice interaction experience. This assistant transcribes your speech, processes it using the Gemini 2.5 Flash model, and responds with a natural British English voice.

🚀 Features

Voice-to-Voice Interaction: Hands-free conversation flow.

British Personality: Custom-tuned system prompts for warm, punchy, and human-like British English responses.

High-Quality TTS: Uses the Gemini TTS engine (Algieba voice) for natural speech synthesis.

Modern UI: Built with Tailwind CSS, featuring a minimalist aesthetic and live visualizer animations.

Single File: Entirely self-contained in one HTML file for easy deployment.

🛠️ Technologies

Frontend: HTML5, Tailwind CSS, JavaScript.

Speech Recognition: Web Speech API (webkitSpeechRecognition).

AI Model: Google Gemini 2.5 Flash.

Speech Synthesis: Google Generative AI TTS API.

📋 Prerequisites

To run this application, you will need a Google Gemini API Key.

Get an API key from Google AI Studio.

Open voice_ai_app.html.

Locate the line const apiKey = ""; and insert your key.

🏃 How to Run

Clone this repository or download the voice_ai_app.html file.

Open the file in a modern web browser (Chrome or Edge recommended for best Web Speech API support).

Click "TAP TO SPEAK".

Grant microphone permissions when prompted.

Speak naturally, wait for the assistant to think, and listen to the response!

⚠️ Important Notes

Microphone Access: The application requires an active internet connection and microphone permissions.

Browser Support: Currently works best in Google Chrome and Microsoft Edge. Safari and Firefox have limited support for the Web Speech API's continuous recognition features.

Autoplay Policies: Browsers often block automatic audio playback. This app includes an "Audio Priming" feature to bypass these restrictions, but if audio fails to play, use the "Listen Again" button.
