# Space Orbit Autopilot — setup and integration status

## Install and enable

1. Install `app-debug.apk`.
2. Open Android Settings → Accessibility → Downloaded apps → Space Orbit Autopilot automation.
3. Turn on **Use Space Orbit Autopilot automation**.
4. Keep your existing ChatGPT, Google AI Studio, Gemini and YouTube Studio sessions signed in. The controller does not ask for passwords or API keys.

## First working handoff (v0.2.0)

1. Open Space Orbit Autopilot and enter a topic.
2. Tap **Generate Script in ChatGPT**.
3. The app opens the installed ChatGPT app. Accessibility attempts to insert the prepared documentary prompt and send it. If the current ChatGPT UI does not expose a detectable composer or Send button, the prompt is copied or left ready for manual review/send.

## Other stages

- **Google AI Studio:** opens AI Studio for voice generation; audio generation and downloading are not automated yet.
- **Gemini:** opens the Gemini app if installed, otherwise Gemini web. Gemini Tasks selection, skill invocation, cloud rendering, and automatic file retrieval are not implemented yet.
- **YouTube Studio:** opens YouTube Studio; metadata preparation/upload automation is not implemented. Final publishing must remain a user approval action.

## Build from GitHub

Upload the contents of this project to the repository root (not the ZIP file alone), preserving `.github/workflows/build-apk.yml`. Then use GitHub → Actions → Build Android APK → Run workflow. Download the artifact named `SpaceOrbitAutopilot-debug-apk` and extract `app-debug.apk`.

## Honest scope

This is an incremental working build, not the finished end-to-end autopilot. Accessibility is a visible-UI bridge and can be affected by app updates, permission prompts, and device-specific layouts. It cannot guarantee unattended operation of third-party apps.
