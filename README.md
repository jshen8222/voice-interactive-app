# Voice Interactive Assistant

A web application that enables voice conversations with an AI assistant using:
- Speech recognition to capture user input
- OpenAI's GPT-4 for natural language processing
- Speech synthesis for audio responses

## Features
- Real-time voice conversation with AI assistant
- Conversation history display
- Secure API key input
- Start/Stop conversation controls
- Status indicators for each interaction stage

## Requirements
1. Modern browser (Chrome recommended)
2. OpenAI API key (from [OpenAI Platform](https://platform.openai.com/))
3. Microphone access
4. Audio output (speakers or headphones)

## Setup & Launch Options

### 🚀 Method 1: Go Live with VSCode (Recommended)
1. Install the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) in VSCode
2. Right-click on `index.html` in VSCode
3. Select "Open with Live Server"
4. The app will automatically open in your default browser

### 🌐 Method 2: Manual Browser Launch
1. Double-click `index.html` to open in your default browser
2. Or drag-and-drop `index.html` onto a browser window

### 🔑 API Key Setup
1. Once the app is running, enter your OpenAI API key in the input field
2. Click "Start Conversation" to begin

## Usage
1. Click "Start Conversation"
2. Speak when you see "Status: Listening..."
3. Wait for processing and audio response
4. Click "Stop" to end the conversation

## Technical Implementation
The app uses:
- **Web Speech API** for:
  - Speech-to-text conversion (`SpeechRecognition`)
  - Text-to-speech synthesis (`SpeechSynthesis`)
- **OpenAI API** for natural language processing
- **Fetch API** for HTTP requests to OpenAI
- **Local browser storage** for conversation history (during session)

## Browser Compatibility
Best supported in Chromium-based browsers (Chrome, Edge). Limited support in Firefox and Safari.

## Security Note
- Your API key is never stored or transmitted anywhere except to OpenAI's API
- The app runs entirely in your browser - no server-side processing
- Microphone access is only enabled during active conversation

## ▶️ Demo
![App Screenshot](app-screenshot.png) *Example: Voice Interactive Assistant in action*

## Troubleshooting
- Ensure microphone permissions are granted
- Verify your OpenAI API key is valid and has credits
- Check browser console for errors (Ctrl+Shift+J in Chrome)
