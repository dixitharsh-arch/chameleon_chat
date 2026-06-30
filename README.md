# Chameleon Chat 🎭

A mood-based AI chatbot built with **Streamlit** and **LangChain** (using Groq's `llama-3.3-70b-versatile` model). Pick any personality — funny, sarcastic, pirate, teacher, or anything else — and chat with an AI that stays in character.

## Features

- Set a custom personality/mood for the AI at the start of each session
- Clean chat interface powered by Streamlit's chat components
- Rename your chat session anytime from the sidebar
- Reset the chat at any time to start fresh with a new mood
- Conversation history is preserved during the session

## Tech Stack

- [Streamlit](https://streamlit.io/) — UI framework
- [LangChain](https://www.langchain.com/) — LLM orchestration
- [Groq](https://groq.com/) — fast LLM inference (Llama 3.3 70B)

## Setup

### 1. Clone the repository

git clone https://github.com/dixitharsh-arch/chameleon_chat.git
cd chameleon_chat

### 2. Install dependencies

pip install -r requirements.txt

### 3. Add your Groq API key

Create a `.env` file in the project root with:

GROQ_API_KEY=your_groq_api_key_here

Get a free API key at [console.groq.com](https://console.groq.com/).

### 4. Run the app

streamlit run mood_chatbot_app.py

The app will open in your browser at `http://localhost:8501`.

## Deployment

This app can be deployed for free on [Streamlit Community Cloud](https://share.streamlit.io/):

1. Push this repo to your own GitHub account
2. Sign in to Streamlit Community Cloud with GitHub
3. Create a new app, pointing to `mood_chatbot_app.py`
4. Add `GROQ_API_KEY` under the app's **Secrets** settings

## License

This project is open source and available for personal and educational use.
