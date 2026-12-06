# LIFE AI Alpha 0.1

This is an installable PWA prototype designed for Android Chrome.

## Included
- Responsive LIFE AI dashboard
- Local task list with completion and deletion
- Study progress tracker
- Water and protein logging
- Voice input where browser SpeechRecognition is supported
- Text-to-speech replies
- Local reminders (in-app checks while page is open)
- Offline caching after first load

## Important limitations
This Alpha does NOT yet include a connected LLM/agent backend, Google Calendar write access, real music-service control, reliable background alarms, phone-wide screen-time access, call listening/recording, or cloud sync. Data is stored in the browser on this device. It is a working prototype, not a production health or scheduling system.

## Publish using Netlify from Android
1. Extract this ZIP on your phone.
2. Open https://app.netlify.com/drop in Chrome and sign in/create an account.
3. Upload the extracted `life_ai_alpha` folder (or drag the folder if the browser supports it).
4. Open the generated `*.netlify.app` URL in Chrome.
5. Chrome menu (⋮) -> Add to Home screen / Install app.

If folder upload is not available on mobile, use Netlify's manual deploy flow from a supported browser or ask someone with a computer to upload the folder. Do not put private API keys in these frontend files.

## Next development milestone
Connect a secure backend (FastAPI) and an AI model through server-side secrets, then add authenticated tool integrations with user approval.
