# Sampatti Sathi: AI-Powered Farmer Assistant

Welcome to **Sampatti Sathi**, an innovative application designed to empower farmers by providing personalized, conversational access to government schemes in India. Built for the [Hackathon Name] on August 17, 2025, this app uses AI to guide farmers through eligibility criteria using speech input, leveraging Retrieval-Augmented Generation (RAG) and natural language
processing. 

# POI DENGI SAVU YERI PUKA DA SHOW ME YOUR OOGIEBOOGIES
```
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
https://youtu.be/SwWiT31DUfs?si=Z5c4YmMfyVt0bINU
```
## Overview

Sampatti Sathi addresses the challenge of inaccessible scheme information for farmers, especially those with language barriers or limited digital literacy. The app allows farmers to speak in English, Hindi, Tamil, or Kannada, receives conversational responses, and provides audio feedback, making it highly accessible.

- **Problem**: Farmers often miss out on subsidies due to complex eligibility and lack of guidance.
- **Solution**: A voice-enabled AI agent that retrieves scheme details from a knowledge base and engages in multi-turn dialogues.

## Installation

### Prerequisites
- Python 3.9+
- Node.js 14+ and npm
- Git

### Setup Instructions

1. **Clone the Repository**
   ```
   git clone https://github.com/[your-username]/sampatti-sathi.git
   cd sampatti-sathi
   ```

2. **Backend Setup**
   - Navigate to the backend directory:
     ```
     cd backend
     ```
   - Create a virtual environment and activate it:
     ```
     python -m venv venv
     venv\Scripts\activate
     ```
   - Install dependencies:
     ```
     pip install -r requirements.txt
     ```
   - Create a `.env` file with your OpenAI API key:
     ```
     OPENAI_API_KEY=your_api_key_here
     ```

3. **Frontend Setup**
   - Navigate to the frontend directory:
     ```
     cd ../frontend
     ```
   - Install dependencies:
     ```
     npm install
     ```

4. **Run the Application**
   - Start the backend:
     ```
     cd ../backend
     venv\Scripts\activate
     python app.py
     ```
   - Start the frontend:
     ```
     cd ../frontend
     npm start
     ```
   - Access the app at `http://localhost:3000`.

## System Architecture

- **Frontend**: React-based UI with mic input for speech.
- **Backend**: Flask API handling audio processing, RAG, and API calls.
- **RAG Engine**: FAISS vector store with embeddings from `knowledge_base.json`.
- **External Services**: OpenAI API for Whisper (STT), TTS, and GPT-4o (LLM).
- **Data Flow**: User speech → Transcription → RAG Query → Conversational Response → Audio Output.



## Technology Stack

- **Frontend**: React, Tailwind CSS, JavaScript, Axios.
- **Backend**: Python, Flask, Flask-Session, LangChain, FAISS.
- **AI/ML**: OpenAI API (Whisper, TTS, GPT-4o), LangChain-OpenAI.
- **Other**: Docker (optional for deployment), Git.

## Features

- **Voice Interaction**: Speak to the app in English, Hindi, Tamil, or Kannada.
- **Conversational AI**: Multi-turn dialogue to gather details (land size, crop, state, category).
- **RAG Integration**: Retrieves scheme details from a pre-loaded knowledge base.
- **Language Support**: Responses in detected language (English, Hindi, Tamil, Kannada).
- **Audio Feedback**: TTS converts responses to audio for accessibility.

## Usage

1. Launch the app by following the installation steps.
2. Click the "Start Mic" button on the UI.
3. Speak your input (e.g., "My farm is 1 hectare").
4. Click "Stop Recording" to process.
5. Listen to the audio response and continue the conversation as prompted.

## Contributing

We welcome contributions! To get started:

1. Fork the repository.
2. Create a branch: `git checkout -b feature-branch`.
3. Commit changes: `git commit -m "Add new feature"`.
4. Push to the branch: `git push origin feature-branch`.
5. Open a Pull Request with a description of your changes.

### Guidelines
- Follow PEP 8 for Python code.
- Ensure tests pass before submitting.
- Add documentation for new features.

## License

This project is licensed under the MIT License.
## Acknowledgments

- Inspired by the need to support India’s 100M+ small farmers.
- Built during [Capital One Launchpad Hackathon] on August 17, 2025.
- Thanks to xAI and OpenAI for API support.

## Contact

For questions or collaboration, reach out at [rithikasivapuranam.s@gmail.com].
