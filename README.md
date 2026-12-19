# AudioApp

A simple Android **audio synthesis** app: a one-octave piano keyboard (Jetpack Compose) that generates sound in real time using a native **C++** audio engine powered by [Google Oboe](https://github.com/google/oboe).

The project demonstrates an Android NDK audio path end to end: Compose touch input → Kotlin/JNI bridge → Oboe low-latency audio callback → sine-wave oscillator voices.

![AudioApp screenshot](https://github.com/user-attachments/assets/d408f5a8-6a99-4e45-9f72-1f83e02896aa)

## Features

- **1-octave piano UI** (C4–B4) with white and black keys, built in Jetpack Compose.
- **Real-time audio synthesis** in native C++ (sine-wave harmonic oscillators).
- **Polyphonic voice model** — 12 chromatic voices (C4..B4) that can be toggled on/off independently.
- **Low-latency output** via an Oboe audio stream (`LowLatency`, shared mode, float format, stereo).
- **JNI bridge** connecting the Compose UI to the native engine.

## How it works (signal path)

1. `MainActivity` creates the `AudioManagement` engine and starts playback on `onStart()` / stops it on `onStop()`.
2. `PianoKeys` (Compose) captures pointer press/release events on each key and calls:
   - `enqueueEvent(note, "REGISTER")` on press
   - `enqueueEvent(note, "REMOVE")` on release
3. `AudioManagement.kt` forwards events through JNI to the native `AudioWrapper`.
4. `AudioWrapper` maps note names to one of 12 `Voice` objects and toggles each voice’s atomic `active` flag.
5. Oboe’s audio callback (`onAudioReady`) runs on the audio thread, sums samples from active oscillators for each frame, and writes stereo float output.

```text
Compose UI (PianoKeys)
        │  press/release (note + REGISTER/REMOVE)
        ▼
Kotlin bridge (AudioManagement, JNI)
        ▼
C++ engine (AudioWrapper + Voice + HarmonicOscillator)
        ▼
Oboe AudioStream callback -> device audio output
```

## Project structure

```text
.
├── app/                                 # Android app (UI)
│   └── src/main/java/com/kotlinpl/audioapp/
│       ├── MainActivity.kt              # lifecycle: start/stop audio engine
│       ├── PianoKeys.kt                 # Compose piano keyboard + pointer handling
│       └── ui/theme/                    # Material theme
├── audio_management/                    # Android library (audio engine)
│   ├── src/main/java/com/kotlinpl/audio_management/
│   │   └── AudioManagement.kt           # Kotlin/JNI API (play/stop/enqueueEvent)
│   └── src/main/cpp/
│       ├── audio_management.cpp         # JNI entry points
│       ├── AudioWrapper.{h,cpp}         # Oboe stream + audio callback + voice control
│       ├── Voice.{h,cpp}                # note name + oscillator + atomic active flag
│       ├── HarmonicOscillator.{h,cpp}  # sine-wave sample generation
│       ├── CMakeLists.txt               # native build (links oboe, android, log)
│       └── oboe/                        # Google Oboe (git submodule)
├── build.gradle.kts
├── settings.gradle.kts
└── gradle/libs.versions.toml
```

## Tech stack

- **Language:** Kotlin (UI) + C++ (audio engine)
- **UI:** Jetpack Compose (Material 3)
- **Audio:** [Oboe](https://github.com/google/oboe) (low-latency audio stream, data callback)
- **Native bridge:** JNI / NDK, CMake
- **Build:** Gradle Kotlin DSL, version catalog, 2 modules (`:app`, `:audio_management`)
- **Android:** minSdk 24, targetSdk 36, Java 11

## Getting started

### Prerequisites

- Android Studio (recent stable)
- Android SDK + **NDK** + **CMake** (install via SDK Manager)
- JDK 11+

### Clone (important: includes Oboe submodule)

```bash
git clone --recurse-submodules https://github.com/MauricioTRP/AudioApp.git
# if you already cloned without submodules:
git submodule update --init --recursive
```

### Run

1. Open the project in Android Studio and let Gradle sync.
2. Make sure the NDK/CMake are installed.
3. Run the `app` configuration on a device or emulator (audio output required).

Tap/press the keys to play notes; release to stop them.

## Notes & possible next improvements

- Normalize mixed polyphonic output (average by active voice count) to avoid clipping on chords.
- Add an amplitude envelope (attack/release) to reduce clicks when notes start/stop.
- Add explicit native engine teardown/release and tighten stream/thread lifecycle handling.
- Show pressed-key visual state and support multiple octaves / velocity.
- Add basic unit/native tests and a small CI build.

## Author

**Mauricio Fuentes** — [github.com/MauricioTRP](https://github.com/MauricioTRP)
