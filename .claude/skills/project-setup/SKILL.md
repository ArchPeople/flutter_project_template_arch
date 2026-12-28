---
name: project-setup
description: Initialize a new app from the Arch Flutter template and handle project-level setup - app name, package/bundle id, repository (Dart package) name, app icon, flavors, cleaning and code generation. Use when starting a project from this template, renaming the app or package, changing the icon, or when the project fails to build after cloning.
---

# Project setup

## Prerequisites

Check the "Requirements" section of `README.md` (Java, Flutter, Dart, Xcode, Android Studio, optional `mason_cli`). The template is pinned to a specific Flutter range; do not upgrade Flutter or packages as part of setup.

## First-time initialization

Run once, right after cloning/downloading:

```bash
dart run .arch/init.dart
```

It prompts for:

1. **App name** - display name; replaced in Android flavors (`android/app/build.gradle.kts`) and iOS schemes/project.
2. **Package name** - e.g. `com.company.app`; applied via `change_app_package_name`.
3. **Repository name** - the Dart package `name:` in `pubspec.yaml`; replaced in every `package:<old>/` import under `lib/`, `bricks/`, and `test/`.

It also creates `.env` with `FLAVOR=development`. Then run:

```bash
dart run .arch/clean.dart && dart run .arch/generate_env.dart
```

> The scripts are interactive (read from stdin). When running them for a user, ask the user for the values first and pipe them in, e.g. `printf 'My App\ncom.company.app\nmy_app\n' | dart run .arch/init.dart`.

## Other setup tasks

| Task | How |
| --- | --- |
| Change only the package / bundle id | `dart run .arch/package_name.dart` |
| Change the app icon | Replace `assets/app_icon/icon.png`, then `dart run flutter_launcher_icons` |
| Change display name per flavor | Android: `resValue("string", "app_name", ...)` in each `productFlavors` block of `android/app/build.gradle.kts`. iOS: the flavor schemes in `ios/Runner.xcodeproj/xcshareddata/xcschemes/` and build settings |
| Clean a broken build | `dart run .arch/clean.dart` (falls back to skipping the Android gradle clean if it fails) |
| Regenerate generated code | `dart run .arch/generate_env.dart` (build_runner clean + build, then `flutter gen-l10n`) |

## Running the app

Flavors: `development`, `staging`, `production` (Android `productFlavors` + iOS schemes). Use the configs in `.vscode/launch.json` or:

```bash
flutter run --flavor development
```

`.env` must exist in the project root and contain `FLAVOR=...`, otherwise code generation of `Env` fails. See the `manage-environment-config` skill.

## Adding a new flavor

1. Android: add a `create("<flavor>") { dimension = "default"; applicationIdSuffix = ".<flavor>"; resValue("string", "app_name", "...") }` block in `android/app/build.gradle.kts`.
2. iOS: duplicate an existing scheme and its build configurations (`Debug-<flavor>`, `Release-<flavor>`, `Profile-<flavor>`) in Xcode.
3. Add a launch config to `.vscode/launch.json` with `"args": ["--flavor", "<flavor>"]`.
4. Document it in `guide/how-to-run.md`.

## Release reminder

When the app is built with values from `.env`, delete or exclude `.env` from distributed sources after generating `env.g.dart` (see README). Never commit `.env`.

## Verify

```bash
flutter analyze
flutter run --flavor development
```
