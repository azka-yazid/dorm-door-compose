# dorm-door-compose

![platform](https://img.shields.io/badge/platform-Android-3DDC84) ![language](https://img.shields.io/badge/Kotlin-1.9-7F52FF) ![minSdk](https://img.shields.io/badge/minSdk-24-blue) ![license](https://img.shields.io/badge/license-MIT-green)

A small Compose app that walks a resident through pick, check and result, with the state held in one ViewModel. Opens a residence hall door for enrolled students and logs who came in.

> Still being filled in. The roadmap below is what I intend to do next.

## Features

- Jetpack Compose UI
- Single ViewModel holding one state
- Photo picker input
- State you can unit test

## Quick start

- [ ] Grab `facerecognitionsdk.aar` from https://github.com/FaceOnLive/Face-Recognition-SDK-Android and drop it in `app/libs/`.
- [ ] Request a licence with your device's machine code (`FaceSdk.machineCode(context)`), then add `face.license=...` to `local.properties`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Deploy to a phone, not an emulator.
- [ ] Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## Configuration

| Setting | Value | What it does |
|---|---|---|
| `Policy.MATCH` | 0.82 | similarity needed to count as the same resident |
| `Policy.LIVENESS` | 0.55 | liveness score needed before a match is even tried |
| `Policy.COOLDOWN_SEC` | 8 | seconds before the same resident can trigger again |
| `Policy.MAX_FAILS` | 3 | failed tries before it hands over to a person |

Tune these on photos from your own devices before trusting them.

## Project layout

- `App.kt`
- `CheckViewModel.kt`
- `FaceSdk.kt`
- `MainActivity.kt`
- `Policy.kt`

## Roadmap

- [x] Jetpack Compose UI
- [ ] Navigation to a history screen
- [ ] Dark theme tuned for the residence entrance
- [ ] Animated result states
- [ ] Screenshot tests

## Related

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.

Part of a bigger onboarding flow? There is a server-side agent for the whole thing: [FaceOnLive/idv-agent](https://github.com/faceonlive/idv-agent).

## License

MIT. See `LICENSE`.
