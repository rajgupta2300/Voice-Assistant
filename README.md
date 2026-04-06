# AI Voice Assistant 🎙️🤖

An intelligent, interactive Voice Assistant that listens to you and helps you manage calendars, contacts, emails, web searches, and personal knowledge effortlessly.

## Features
- **Vocal Interaction**: Fully integrated Speech-to-Text (STT) and Text-to-Speech (TTS).
- **Productivity Tools**: Automates Google Calendar management, Google Contacts handling, and sending emails via Gmail.
- **Web & Knowledge Search**: Conducts real-time web searches and fetches your personal saved notes.

## Setup Instructions

1. **Clone the repository:**
   ```sh
   git clone https://github.com/rajgupta2300/Voice-Assistant.git
   cd Voice-Assistant
   ```

2. **Virtual Environment & Dependencies:**
   ```sh
   python -m venv venv
   source venv/bin/activate # On Windows use `venv\Scripts\activate`
   pip install -r requirements.txt
   ```

3. **Environment Setup:**
   Create a `.env` file in the root directory:
   ```env
   GOOGLE_API_KEY=your_api_key
   DEEPGRAM_API_KEY=your_api_key
   TAVILY_API_KEY=your_api_key
   GEMINI_API_KEY=your_api_key
   GROQ_API_KEY=your_api_key
   ```

4. **Google API Credentials**: Set up credentials for Google Calendar, Contacts, and Gmail APIs according to the Google Developer docs, and place your credentials file in the current setup location.

## Running the Application
To start chatting with your new assistant:
```sh
python main.py
```
*Tip: Just say "goodbye" to stop the assistant.*

## Contact
Created and maintained by **Raj Gupta**. Feel free to explore, open issues, or suggest improvements!
