# AI Travel SMS Generator

A simple FastAPI backend with Twilio SMS integration and a static frontend.

## What this project includes

- **Backend**: FastAPI app with SMS routes
- **Twilio service**: send SMS via Twilio
- **Static frontend**: web page in `public/index.html`
- **Environment config**: `.env.example` for required settings

## Setup

1. Create and activate a Python virtual environment:
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # Windows Git Bash or PowerShell: source venv/Scripts/activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Copy `.env.example` to `.env` and add your Twilio credentials:
   ```bash
   cp .env.example .env
   ```

4. Add your Twilio values to `.env`:
   ```env
   TWILIO_ACCOUNT_SID=AC...your sid...
   TWILIO_AUTH_TOKEN=your_auth_token
   TWILIO_PHONE_NUMBER=+91xxxxxxxxxx
   ```

   - `TWILIO_PHONE_NUMBER` must be a valid Twilio sender number
   - `phone` entered in the app must be a different destination number

## Run the backend

```bash
uvicorn app.main:app --reload
```

Open `http://127.0.0.1:8000` in your browser.

## Frontend setup

The React frontend lives in `frontend/`.

1. Install frontend dependencies:
   ```bash
   cd frontend
   npm install
   ```

2. Run the frontend locally during development:
   ```bash
   npm run dev
   ```

3. Build the frontend for production:
   ```bash
   npm run build
   ```

   The build output will be written to `backend/public` and served by FastAPI.

## How it works

- The page sends a POST request to `/send-ai-sms`
- The backend generates a travel SMS message using `app/services/ai_service.py`
- The backend sends the SMS via Twilio with `app/services/sms_service.py`

## API routes

- `POST /send-ai-sms` — send generated travel SMS
- `POST /send-sms` — send custom SMS message
