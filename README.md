# J.A.R.V.I.S.

Wake-word activated AI assistant powered by Claude. API key stays safely on the backend.

## Setup

1. Install dependencies:
   npm install

2. Add your API key:
   Open `.env` and replace `your_api_key_here` with your key from https://console.anthropic.com

3. Start the server:
   npm start

4. Open Chrome and go to:
   http://localhost:3000

## Usage

- Click **Activate**
- Say **"Hi Jarvis"** to start recording
- Speak your command
- Say **"Stop Jarvis"** to send and get a response

## File Structure

jarvis/
├── server.js        ← Node.js backend (API key lives here)
├── .env             ← Your secret API key (never commit this)
├── .gitignore       ← Keeps .env out of git
├── package.json
└── public/
    └── index.html   ← Frontend UI
