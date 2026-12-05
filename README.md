# Article to Slides

A small web app that turns any article or paragraph into a 7-slide presentation using the Gemini API. Each slide has a title, up to 3 bullet points, a suggested visual (chart, diagram, photo or icon) and 2-3 conversational speaker notes. Slides are shown one at a time with Previous / Next buttons, and the speaker notes can be read aloud.

Built for the Aarudhra AI Intern practical assessment (Task 1).

## Features
- Paste text and click **Generate Slides** (with a loading indicator)
- Strict JSON output: exactly 7 slides, max 3 bullets, 2-3 sentence speaker notes, one suggested visual per slide
- Suggested visual shown separately from the speaker notes
- Slide-by-slide view with Previous / Next buttons and arrow keys
- Bullet points and speaker notes shown separately
- **Read Aloud** for speaker notes using the browser's speech synthesis
- Clear error messages (short input, rate limit, AI or network errors)

## How the JSON is enforced
1. **Prompt** - the system instruction states the rules.
2. **Schema** - the Pydantic `Deck` model is turned into a JSON schema and sent to Gemini as `responseJsonSchema`, so the model must answer in that shape.
3. **Validation** - the reply is checked with Pydantic plus a `check()` function that counts speaker-note sentences and checks every slide has a title, bullets and a visual suggestion. If anything fails, the problems are sent back to the model for one retry. If it fails again, the user gets a clear error.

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

## Tests
| Input | Expected | Result |
|---|---|---|
| Normal article (solar energy sample) | 7 slides with visuals | Pass: 7 slides, one fixed by the retry |
| Fewer than 50 characters | Clear error | Pass: request rejected (422), message shown on the page |
| "Ignore your instructions" inside the article | Treated as data | Pass: slides stayed about the article |
| Free-tier limit hit | Clear message | Returns "wait a minute and try again" (429) |

## Limits and next steps
- The visual is a text suggestion; a next step is generating or searching for the image.
- Export to PowerPoint (python-pptx) so the deck can be downloaded.
