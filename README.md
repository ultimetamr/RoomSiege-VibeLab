# RoomSiege · Vibe Lab Android Gradle Project

RoomSiege is a mixed-reality tower-defense game for PICO headsets. Players build and position defensive towers in a real room, use support abilities, and protect the core through ten waves of enemies. The game also includes a sandbox, an in-game store, a collection screen, and three difficulty levels.

This repository contains the Android Gradle export used for PICO Vibe Lab cloud builds. The Unity source project is maintained at [ultimetamr/RoomSiege](https://github.com/ultimetamr/RoomSiege).

## Vibe Lab submission

- GitHub repository `https://github.com/ultimetamr/RoomSiege-VibeLab`
- Build directory the repository root
- Gradle task `:launcher:assembleRelease`
- Submit the full commit ID of the desired commit in this repository

The repository root is the exported Gradle project. It includes `launcher`, `unityLibrary`, `shared`, and Unity's Gradle settings. It is not the Unity source-project root.

## Build configuration

| Setting | Value |
| --- | --- |
| Unity | 6000.6.11f1 |
| Android Gradle Plugin | 9.1.1 |
| Gradle | 9.3.1 |
| Java | 17 |
| Compile SDK / Target SDK | 36 / 36 |
| Minimum SDK | 29 |
| NDK | 27.2.12479018 |
| ABI | arm64-v8a |
| Application ID | `com.ultimetamr.roomsiege.vibelab` |
| Version | 0.1.1, versionCode 2 |

The checked-in Gradle Wrapper pins Gradle 9.3.1, which is required by Android Gradle Plugin 9.1.1. Use a compatible Android SDK, NDK, and Java 17 installation for local builds.

The application ID was changed from `com.roomsiege.mr` after PICO Vibe Lab reported a package collision. `Validation/build-validation.json` records a successful build of the previous ID and does not validate this renamed package. Run a fresh build before distributing it.

```sh
./gradlew --no-daemon --console=plain :launcher:assembleRelease
```

The APK is written to `launcher/build/outputs/apk/release/launcher-release.apk`. Local build outputs and `local.properties` are ignored and are not committed. The Unity template's local Release configuration uses the standard Android debug signing key for build validation. Vibe Lab should perform its cloud packaging and signing workflow for submission.

## Updating the export

After changing the Unity project, export a fresh Android Gradle project with the matching Unity version. Replace the generated Gradle modules and root configuration here, retain the runtime provenance and validation records, then run the release task before submitting the resulting repository commit.

`build-provenance.json` records the source commits, toolchain, and SHA-256 values for the critical runtime inputs. The root build also checks these hashes before module pre-build tasks. `Validation/build-validation.json` records the latest local verification and its boundaries.

## PICO requirements and third-party components

Review the current [PICO Vibe Lab requirements](https://developer.picoxr.com/zh/document/distribute/pico-vibelab-requirements/) before submission. Unity projects must be exported as an Android Gradle project for the cloud build flow.

The exported project contains compiled Unity and PICO runtime components needed by the application. Their use and distribution remain subject to the applicable third-party terms. A successful local Gradle build does not establish that a Vibe Lab cloud job, review, or headset playtest has passed.
