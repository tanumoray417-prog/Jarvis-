JARVIS Android Starter (web prototype)

Files:
- index.html: interface, basic text commands, browser speech recognition and speech output
- manifest.json and sw.js: PWA metadata/offline shell

Important limitations:
1. This is a starter prototype, not an APK.
2. For microphone speech recognition and installable PWA behavior, host these files on an HTTPS website, then open it in Chrome on Android.
3. Full conversational AI requires a secure backend that stores the AI API key server-side. Do not put API keys in index.html.
4. Always-on "Hey JARVIS" listening and deep custom voice require native Android/background-service work and are not provided by this prototype.
