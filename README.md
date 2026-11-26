# Qt-Firebase-Client

[![Qt](https://img.shields.io/badge/Qt-5-41CD52?logo=qt&logoColor=white)](https://www.qt.io/)
[![C++](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Firebase](https://img.shields.io/badge/Firebase-C%2B%2B%20SDK-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/download/cpp)
[![CMake](https://img.shields.io/badge/build-CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)

**English** | [简体中文](README.zh_CN.md)

A Qt Widgets application that links the **Firebase C++ SDK** and creates a `firebase::App` from `main()`, i.e. the smallest working starting point for adding Firebase (Google Analytics in particular) to a desktop Qt client.

## What it does

- **Creates the Firebase app before the UI** — `main()` calls `firebase::App::Create()`, which picks up the platform config (`GoogleService-Info.plist`, `google-services-desktop.json` or `google-services.json`) from the working directory; the window is only shown afterwards.
- **Links the desktop SDK correctly** — `firebase_analytics.lib` and `firebase_app.lib` are taken from `tripartite/firebase/libs/windows/VS2019/MD/<x86|x64>/Release`; the link order (analytics first, app second) is the one that actually runs.
- **Architecture-aware** — the CMake script detects 32/64-bit and selects the matching Firebase library directory, so the same project builds for Win32 or x64.
- **Headers already vendored** — `tripartite/firebase/include` contains the full SDK headers (`app.h`, `analytics.h`, `auth.h`, `firestore.h`, …), so only the prebuilt libraries have to be added.
- **Explicit `AppOptions` variant kept** — an alternative initialisation with `api_key` / `app_id` / `project_id` is preserved behind `#if 0` as a reference for projects that cannot ship a config file.

## Setup

1. Download the [Firebase C++ SDK](https://firebase.google.com/download/cpp) for desktop (VS2019, MD runtime) and unpack it.
2. Copy its `include` and `libs` folders into `tripartite/firebase/` — the headers are already here, so only `libs` is strictly required.
3. Register your own Firebase project, then place its `google-services-desktop.json` (or `GoogleService-Info.plist`) where the executable can find it.
4. Build and run; uncomment `firebase::analytics::Initialize(app)` in `main.cpp` to start the analytics session.

## Build

```bash
./build.bat                                   # Visual Studio 2022, Win32
# or
cmake -S . -B build -G "Visual Studio 17 2022" -A Win32
cmake --build build --config Release
```

Requirements: CMake ≥ 3.5, Qt 5 or Qt 6 (Widgets, Network), a C++17 compiler, and the Firebase C++ desktop libraries described above. The executable is written to `bin/`.

## Notes

This repository is a scaffold: it proves the SDK can be linked and initialised from Qt, while event logging itself is left to the integrating project. Do not reuse the sample Firebase project id — create your own and keep its config file out of version control.

## Links

- [Firebase C++ setup guide](https://firebase.google.com/docs/cpp/setup)
- Related: [qt-designer-custom-widgets](https://github.com/SunnyCapturer/qt-designer-custom-widgets) — Sunny widget library
