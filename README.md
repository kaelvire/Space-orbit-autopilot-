# Space Orbit Autopilot

Android controller for a user-started documentary production workflow.

## Version 0.2.0

This build adds the first real Accessibility handoff:

1. Enter a documentary topic.
2. Tap **Generate Script in ChatGPT**.
3. Space Orbit opens the already-installed ChatGPT app.
4. If the Accessibility service is enabled and ChatGPT exposes its composer, the app inserts the prepared script prompt and taps a detectable Send control. If it cannot safely detect the composer/send control, it copies the prompt or leaves it ready for review.

The other pipeline cards open Google AI Studio, Gemini, and YouTube Studio (or their web destinations) as handoffs. They are not yet fully automated. YouTube publication is never performed by this app.

## Requirements

- Android 8.0+
- ChatGPT installed and already signed in
- Space Orbit Autopilot Accessibility service enabled by the user
- Internet access for the destination apps

## Build

The GitHub Actions workflow builds a debug APK on every push to `main`, or manually from **Actions → Build Android APK → Run workflow**. Download the `SpaceOrbitAutopilot-debug-apk` artifact and extract `app-debug.apk`.

## Important limitations

Accessibility automation depends on the visible app UI. ChatGPT can change its layout or expose controls differently by version/device. The app therefore falls back to copying or pre-filling the prompt rather than claiming a successful send. Google AI Studio, Gemini Tasks/cloud rendering, file transfer, and YouTube metadata/upload automation still require implementation and device testing. No API keys or separate account login are used by this controller.
