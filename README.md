# Groq AI Chat (Flask)

A lightweight Flask web application powered by the Groq API that supports multi-turn chat conversations with input validation and a clean responsive UI.

## Live Demo

- **Web App:** [https://docker-ci-cd.vercel.app/](https://docker-ci-cd.vercel.app/)

## Features

- **Multi-Turn Chat:** Sends conversation history (`user` and `assistant` messages) to `/chat` while capping history at 20 messages.
- **Input Validation:** Validates request payloads, message roles, non-empty content, and handles upstream API errors cleanly (`502` on Groq errors).
- **Responsive Chat UI:** Clean dark-mode interface in `templates/index.html` with `Enter` to send, `Shift+Enter` for a new line, auto-expanding textarea, and chat clearing.

## Project Structure

```text
.
├── app.py
├── requirements.txt
├── .env
├── .gitignore
└── templates/
    └── index.html

    Setup & Installation
Create and activate a virtual environment

Bash
python -m venv venv
.\venv\Scripts\Activate.ps1
Install dependencies

Bash
pip install -r requirements.txt
Configure environment variables

Create a .env file in the project root:

Code snippet
GROQ_API_KEY=your_actual_groq_api_key_here
GROQ_MODEL=llama-3.3-70b-versatile
Run the application

Bash
python app.py
Open http://127.0.0.1:5000 in your browser.

API Endpoint
POST /chat
Expects a JSON payload:

JSON
{
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
200 OK: { "response": "..." }

400 Bad Request: Missing/empty messages, more than 20 messages, or invalid message structure/role.

502 Bad Gateway: Failure while calling the Groq API.

Running Tests
Bash
pytest