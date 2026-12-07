# Selam: an Amharic voice assistant

[![ci](https://github.com/archigosee/Digital-Assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/archigosee/Digital-Assistant/actions/workflows/ci.yml)

Selam (ሰላም) is a voice assistant for Android that you talk to in Amharic. Tap the mic and say
"ነገ ጠዋት 3 ሰዓት አስታውሰኝ" or "set a timer for ten minutes"; the app records it, a small proxy asks
Google Gemini for a structured answer (the transcript, the intent, its slots and a reply in
Amharic), and the app acts on it.

Phone assistants still barely understand Amharic, and that's the gap this is for.

> **Work in progress.** Done: the Flutter app (recording, live waveform, chat UI, English/Amharic
> chrome, an offline mock so every intent can be tried) with its tests. Next: the Gemini proxy,
> on-device reminders, notes and timers, web and phone actions, text-to-speech, and a public APK.

## How it's built

```
app/     Flutter app (package selam, com.archigosee.selam)
server/  Vercel serverless proxy for Gemini (in progress)
```

- **A fixed contract between app and proxy.** The proxy answers
  `{transcript_am, intent, slots, reply_am}` using Gemini's structured output, so the app never parses
  free text. Unknown intents fall back to `chat`.
- **The API key never touches the phone.** Gemini is called only from the proxy, with the key in
  Vercel's environment. The proxy hands each install a signed token and rate-limits by it. That part
  is written and tested in `server/`; wiring the app to it is the next step.
- **Swappable backend.** Screens talk to an `AssistantBackend` interface. Until the proxy is
  configured, `MockAssistant` stands in: typed text goes through an Amharic/English keyword
  classifier, and each voice recording plays the next built-in sample sentence.
- **Testable widgets.** The recorder is created lazily so widget tests run without the native
  plugin, and the main widgets have stable keys. `flutter test` covers the mock classifier, the
  response contract and the UI.
- Ge'ez script renders with a bundled Noto Sans Ethiopic, so it doesn't depend on the phone's fonts.

## Intents

`chat`, `set_reminder`, `add_note`, `set_timer`, `web_search`, `open_url`, `weather`, `news`,
`ethiopian_date`, `call_contact`, `send_sms`, `open_app`.

Calls and SMS are meant to stop at a confirmation sheet; nothing will be sent without a tap.

## Run it

Flutter 3.x and the Android SDK:

```bash
cd app
flutter pub get
flutter test
flutter run
```

With no proxy configured the app starts in offline demo mode.

The proxy's tests (tokens, rate limiting, the Gemini request and response handling) run with Node 22:

```bash
cd server
npm test
```

## Credits

Noto Sans Ethiopic © The Noto Project Authors, SIL Open Font License (`app/assets/fonts/OFL.txt`).
