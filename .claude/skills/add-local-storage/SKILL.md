---
name: add-local-storage
description: Persist key-value data locally in the Arch Flutter template using the Hive-based LocalStorage service - add a StorageKey, create a local data class in core/data/local, register it in get_it and use it from a repository. Use for caching, tokens, onboarding flags, user preferences or any on-device persistence.
---

# Add local storage data

Layering:

```text
Cubit → <Feature>Repository → <Name>Data (core/data/local) → LocalStorage (Hive box "app_storage")
```

Reference: `lib/core/data/local/app_status_data/app_status_data.dart`.

## 1. Storage key

Add a constant to `lib/core/data/local/storage_key.dart`:

```dart
static const String onboardingStorageKey = 'onboarding_storage_key';
```

## 2. Local data class

`lib/core/data/local/<name>_data/<name>_data.dart`:

```dart
class OnboardingData {
  final LocalStorage localStorage;

  OnboardingData({required this.localStorage});

  final String _key = StorageKey.onboardingStorageKey;

  Future<void> setOnboarded({required bool value}) =>
      localStorage.setValue(key: _key, value: value.toString());

  bool isOnboarded() => localStorage.getValue(key: _key) == 'true';

  Future<void> clear() => localStorage.deleteValue(key: _key);
}
```

Notes about `LocalStorage` (`lib/core/services/local_storage/local_storage.dart`):

- `getValue` returns `String?`, so store values as strings. For objects, store `jsonEncode(dto.toJson())` and decode with the DTO's `fromJson`.
- API: `setValue`, `getValue`, `deleteValue`, `clearAllValue`.
- The box is opened in `main.dart` (`getIt<LocalStorage>().openBox()`). If you read storage during startup, make sure the box is opened (await it) before use.
- Do not store secrets in plain Hive for production; prefer a secure storage package (see `manage-dependencies`) wrapped as a new service.

## 3. Register

`lib/core/dependencies/modules/local_data_module.dart`:

```dart
getIt.registerLazySingleton<OnboardingData>(
  () => OnboardingData(localStorage: getIt<LocalStorage>()),
);
```

## 4. Use through a repository

Inject the local data class into the feature repository (`<Feature>RepositoryImpl({required this.onboardingData})`), expose methods on the abstract repository, and update its registration in `repository_module.dart` (above the mason anchor). Cubits never call `LocalStorage` directly.

## Verify

```bash
flutter analyze
flutter test
```
