# Gemini setup and troubleshooting

Sustain IQ sends crop photos to Gemini only when `GEMINI_API_KEY` is configured on the FastAPI backend.

## 1. Configure the backend

Copy `backend/.env.example` to `backend/.env`, then set:

```dotenv
GEMINI_API_KEY=your_google_ai_studio_key
GEMINI_MODEL=gemini-3.5-flash-lite
```

Do not commit `backend/.env`, paste the key into React, or share the key in screenshots. Restart FastAPI after changing the file.

For Docker Compose, set `GEMINI_API_KEY` in the project-root `.env`; Compose passes it to the API container.

## 2. Test the connection

Sign in to Sustain IQ and open **Settings → Test Gemini connection**. This sends a small text-only request using the configured model. It checks key permissions, model availability and basic API connectivity.

Then upload a real crop photo. The photo test verifies the multimodal image request as well.

## 3. Model choice

The default is `gemini-3.5-flash-lite`, the migration target Google announced for Gemini 2.5 Flash requests effective December 1, 2026. `gemini-3.8-flash` is another documented migration option. Model access and quota are controlled by the Google AI Studio project attached to the key.

If you use another model, set its exact model ID in `GEMINI_MODEL`. It must support `generateContent` and image input for crop-photo assessment.

## 4. Common errors

- **400**: Request/model configuration was rejected. Check backend logs for Google's response text.
- **401 / 403**: Key is invalid, restricted incorrectly, or lacks API access. Check the key and Gemini API restrictions in AI Studio.
- **404**: The model ID is unavailable to this key/project. Try `gemini-3.5-flash-lite` or `gemini-3.8-flash`.
- **429**: Project quota or rate limit reached. Review usage, quota and billing in AI Studio.
- **5xx / timeout**: Temporary upstream or network problem. Retry later.

The backend prints a truncated upstream error response for diagnosis. It never prints the API key. User-facing records remain safe: if Gemini fails, the photo and supplied sensor readings are saved, but no visual diagnosis or health score is fabricated.

## 5. Privacy

When assessment is enabled, the current and (if available) previous crop photo, supplied sensor readings and farmer notes are sent to Google's Gemini API for processing. Tell users and obtain appropriate consent before enabling this for real farmers.
