---
name: manage-dependencies
description: Add, swap, upgrade or remove pub packages in the Arch Flutter template with exact version pinning, respect the pinned Flutter/Dart SDK, wrap third-party SDKs as services and register them in get_it modules. Use when installing a package, integrating an SDK (Firebase, analytics, secure storage, etc.), registering a new injectable class, or upgrading versions.
---

# Manage dependencies

## Adding a package

1. Check compatibility with the SDK in `pubspec.yaml` (`environment: sdk:`) and the Flutter version in `README.md` "Requirements". Do not upgrade Flutter/Dart to make a package fit; pick a compatible version instead.
2. Add it with an **exact version** (this template pins every package, no `^`):

```bash
flutter pub add some_package:1.2.3
flutter pub add dev:some_dev_package:4.5.6
```

Then confirm `pubspec.yaml` shows `some_package: 1.2.3` (remove a `^` if one was added).

3. Run `flutter pub get` and `flutter analyze`.
4. If the package is a notable capability, add it to the "What's included" list in `README.md`.

Prefer packages already in the template before adding new ones: `dio` (HTTP), `hive_ce` (storage), `get_it` (DI), `go_router` (routing), `flutter_bloc` (state), `fpdart` (Either), `freezed`/`json_serializable` (models), `envied` (env), `equatable`, `intl`.

## Wrapping an SDK as a service

Third-party SDKs are accessed through a service class, never directly from cubits or widgets:

1. `lib/core/services/<name>/<name>.dart` - a thin class exposing only what the app needs (e.g. `SecureStorage`, `AnalyticsService`).
2. Register it in `lib/core/dependencies/modules/service_module.dart`:

```dart
getIt.registerLazySingleton<AnalyticsService>(() => AnalyticsService());
```

3. If it needs async initialization, add the init call in `main()` in `lib/main.dart` after `Injection().initializeDependencyInjection()` (like `getIt<ApiFetch>().initializeDio()`).
4. Data sources/repositories receive it through constructor injection from `getIt`.

## get_it module map

| Class type | Module file |
| --- | --- |
| Services (`ApiFetch`, `LocalStorage`, SDK wrappers) | `modules/service_module.dart` |
| Local data sources (`core/data/local/...`) | `modules/local_data_module.dart` |
| Remote data sources (`core/data/remote/...`) | `modules/remote_data_module.dart` |
| Feature repositories | `modules/repository_module.dart` (above the mason anchors) |

Use `registerLazySingleton`. Cubits are **not** registered in get_it; they are created by `BlocProvider` in the view.

## Swapping a core package

The template allows swapping packages (README: "feel free to do it"). When swapping (e.g. `dio` → `http`), keep the public API of the wrapper service (`ApiFetch`, `LocalStorage`) stable so data sources don't change, then update `README.md` and the relevant `guide/` page.

## Upgrading

Only upgrade when asked. Upgrade one package at a time to an exact version, run `dart run .arch/generate_env.dart` if it is a code generator, then `flutter analyze` and `flutter test`.
