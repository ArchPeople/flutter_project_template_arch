---
name: manage-environment-config
description: Manage environment variables, secrets and app configuration in the Arch Flutter template - .env keys, envied `Env` fields (obfuscated), the static `Config` class, flavors (development/staging/production) and per-environment base URLs. Use when adding API keys, base URLs, feature flags, or anything that differs per environment.
---

# Manage environment & config

```text
.env (git-ignored)  →  lib/core/config/env/env.dart (envied, obfuscated)  →  lib/core/config/config.dart (Config)  →  app code
```

App code reads **only `Config`**, never `Env` or `.env` directly.

## Add an environment value

1. `.env` (project root, never committed):

```bash
FLAVOR=development
API_BASE_URL=https://api.dev.example.com
```

`FLAVOR` is mandatory.

2. `lib/core/config/env/env.dart`:

```dart
@Envied(path: '.env', obfuscate: true)
abstract class Env {
  @EnviedField(varName: 'FLAVOR')
  static final String flavor = _Env.flavor;

  @EnviedField(varName: 'API_BASE_URL')
  static final String apiBaseUrl = _Env.apiBaseUrl;
}
```

Field name = camelCase of the key (`OTHER_KEY_1` → `otherKey1`).

3. `lib/core/config/config.dart`:

```dart
static String apiBaseUrl = Env.apiBaseUrl;
```

4. Regenerate (never edit `env.g.dart`):

```bash
dart run .arch/generate_env.dart
```

5. Tell the user which keys they must add to their own `.env`, and update the example in `guide/how-to-run.md` with the new key (placeholder value only).

## Non-secret static config

Values that are not secret and identical across environments (timeouts, page sizes, `navigatorKey`) go straight into `Config` as `static` fields. Dio timeouts live in `ApiFetch.initializeDio()`.

## Flavors

- Native flavors: `development`, `staging`, `production` (Android `productFlavors`, iOS schemes, `.vscode/launch.json`). They control app id suffix and display name.
- `.env` values are baked in at code-generation time, so switching `--flavor` does **not** switch `.env`. To build another environment either:
  - update `.env` (e.g. `FLAVOR=staging` + matching values) and re-run `dart run .arch/generate_env.dart` before building, or
  - keep all environment values in `.env` with distinct keys and select in `Config` based on `Config.flavor`.
- To add a new native flavor, see the `project-setup` skill.

## Security

- `obfuscate: true` makes extraction harder but **not impossible**; never ship truly sensitive server secrets in the app.
- Never commit `.env` or paste real secrets in code, docs or tests.
- Remove `.env` from distributed sources after generating config for a release build (see README).
