# Space Orbit Autopilot — setup and integration guide

## First: what you have now
The ZIP is an Android **starter project**, not a finished autopilot app and not an APK.
It has a dashboard and a placeholder Accessibility Service. It does not yet connect to ChatGPT, Google AI Studio, Gemini Tasks, or YouTube.

## Build the APK without a computer
You can use GitHub in your phone browser:
1. Sign in to GitHub.
2. Create a new repository, for example `space-orbit-autopilot`.
3. Extract the downloaded project ZIP on your phone.
4. Upload the files and folders inside the extracted folder to the repository root. Keep `.github/workflows/build-apk.yml` in exactly that path.
5. Open the repository's **Actions** tab.
6. Choose **Build Android APK** and run the workflow (or push a commit to `main`).
7. When it finishes successfully, open the workflow run and download the artifact named `SpaceOrbitAutopilot-debug-apk`.
8. Extract that artifact ZIP and install `app-debug.apk`.

If GitHub's mobile website makes folder uploads difficult, use GitHub's browser upload page in desktop-site mode, or ask me for a simpler upload method.

## How the AI services will connect (design plan)
- ChatGPT: the ChatGPT Android app can be opened through an Android intent/deep link, but a third-party app cannot safely or reliably control its internal chat UI as if it were an official integration. A proper programmatic integration normally uses the OpenAI API, which is separate from a ChatGPT subscription and may cost money.
- Google AI Studio / Gemini: use a Google AI Studio API key and Gemini API only if the selected model and usage are available on the free tier. API keys must be stored securely on a backend, not hard-coded in the APK.
- Gemini Tasks: do not assume there is a public API for creating/running Gemini Tasks or attaching the installed Skill. The current design would need an explicitly supported interface or carefully supervised UI automation. This is the largest integration uncertainty.
- YouTube: the official YouTube Data API can upload videos, but it requires Google Cloud project setup, OAuth consent and quota. New/unverified API projects can have upload restrictions. Alternatively, use a supervised YouTube Studio handoff.
- Files: the app needs a reliable transfer method for script, narration, rendered MP4 and thumbnail. This is a separate feature to implement.

## Recommended safe build order
1. Make the dashboard and project storage work.
2. Add a script handoff and let the user review/save the script.
3. Add narration generation and file import.
4. Add Gemini Tasks handoff and verify that the installed Skill can be invoked.
5. Add video/thumbnail receipt and quality checks.
6. Add YouTube upload, keeping a human approval before publishing.

## Security
Never paste API keys into chat, commit them to GitHub, or embed them in the Android app. Use Android secure storage for user tokens and a backend secret store for server API keys. Do not enable Accessibility until there is a real, user-started automation flow to test.
