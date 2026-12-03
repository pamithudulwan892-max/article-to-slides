# Article to Slides

A small web app that turns any article or paragraph into a 5-slide presentation using the Gemini API. Each slide has a title, up to 3 bullet points and 2-3 conversational speaker notes. Slides are shown one at a time with Previous / Next buttons, and the speaker notes can be read aloud.

Built for the Aarudhra AI Intern practical assessment (Task 1).

## Features
- Paste text and click **Generate Slides** (with a loading indicator)
- Strict JSON output: exactly 5 slides, max 3 bullets, 2-3 sentence speaker notes
- Slide-by-slide view with Previous / Next buttons and arrow keys
- Bullet points and speaker notes shown separately
- **Read Aloud** for speaker notes using the browser's speech synthesis
- Clear error messages (short input, rate limit, AI or network errors)

## How the JSON is enforced
1. **Prompt** - the system instruction states the rules.
2. **Schema** - the Pydantic `Deck` model is turned into a JSON schema and sent to Gemini as `responseJsonSchema`, so the model must answer in that shape.
3. **Validation** - the reply is checked with Pydantic plus a `check()` function that counts speaker-note sentences. If anything fails, the problems are sent back to the model for one retry. If it fails again, the user gets a clear error.

## Tech stack
- Python, FastAPI, Pydantic, httpx
- Plain HTML, CSS and JavaScript
- Gemini API (free tier, Google AI Studio)

## Run it locally
```
pip install -r requirements.txt
copy .env.example .env      # then paste your Gemini API key into .env
python -m uvicorn main:app --reload
```
Open http://127.0.0.1:8000

## Project structure
```
main.py            FastAPI backend: /api/slides endpoint, Gemini call, validation
static/index.html  The page: input, slide view, navigation, read aloud
requirements.txt   Python packages
.env.example       Example settings (the real .env is not committed)
```
