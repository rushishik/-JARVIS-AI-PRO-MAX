# JARVIS AI PRO MAX (Android starter)

## What works in this starter
- Blue holographic Android interface
- Native Android speech recognition (microphone permission)
- Native Android text-to-speech replies
- Chat screen connected to a configurable HTTPS backend endpoint

## Important AI setup
This project does **not** contain an OpenAI API key or a ready-made ChatGPT backend. To get real ChatGPT answers, deploy a secure backend endpoint that accepts:
`POST /chat` with `{"message":"..."}` and returns `{"reply":"..."}`.
Enter the full HTTPS endpoint in JARVIS > Settings. Keep your API key on the backend only.

## Build APK from Android phone (GitHub Actions)
1. Create a GitHub repository and upload the contents of this ZIP.
2. Open the repository's **Actions** tab.
3. Enable Actions if GitHub asks.
4. Run **Build JARVIS APK** (or push to `main`).
5. Open the completed workflow run, download the `JARVIS-AI-debug-apk` artifact, extract it, and install `app-debug.apk`.
6. If Android blocks installation, allow "Install unknown apps" for the app you used to open the APK.

A GitHub account and internet connection are required for this cloud build. This is a debug APK starter, not a Play Store release build.
