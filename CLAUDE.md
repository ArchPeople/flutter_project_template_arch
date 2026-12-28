# CLAUDE.md

Project instructions for Claude Code in a project created from the **Arch Flutter Project Template**. Claude Code loads this file automatically at the start of every session.

Task-specific, step-by-step procedures are Claude Code **skills** in [.claude/skills](.claude/skills) (loaded automatically when a task matches a skill's description, or invoked with `/<skill-name>`). Role-based **subagents** live in [.claude/agents](.claude/agents) (delegated automatically, or requested explicitly, e.g. "use the flutter-architect subagent to plan this").

## Project at a glance

- Flutter app template: **Cubit (flutter_bloc) + Repository + Data source**, dependency injection with **get_it**, routing with **go_router**, functional error handling with **fpdart** `Either`.
- Package name: read `name:` in [pubspec.yaml](pubspec.yaml). In this file it is written as `<package_name>` because `.arch/init.dart` renames it per project. Always use `package:<package_name>/...` absolute imports.
- Required toolchain: see the "Requirements" section of [README.md](README.md). Do not upgrade Flutter/Dart or packages unless asked.

## Folder map (where things go)

```text
lib/
├── main.dart                     # Bootstrap: DI, Hive, Dio, global cubits, MaterialApp.router
├── app/                          # App-wide presentation layer
│   ├── assets/                   # AssetColors, AssetImages (constants only)
│   ├── global/                   # App-wide cubits (SystemModeCubit, LocaleCubit), provided in main.dart
│   ├── localizations/            # app_<lang>.arb (only .arb is committed, Dart files are generated)
│   ├── navigation/               # router.dart, path/, object/ (route "extra" args), animation/, observer/
│   ├── themes/                   # context.themePadding/themeMargin/themeBorder/themeFont (scaled), ThemeShadow, ThemeSystemMode, ThemeDeviceDimension
│   └── widgets/                  # Atomic design: atoms/ → molecules/ → organisms/
├── core/                         # Non-UI shared layer
│   ├── common/                   # base/ (BaseFailureResponse), enums/, type_def/ (ApiResult), view_state/ (ViewState)
│   ├── config/                   # Config (static app config) + env/ (envied, generated from .env)
│   ├── data/
│   │   ├── local/                # StorageKey + local data sources (Hive via LocalStorage)
│   │   └── remote/               # ApiPath + remote data sources, each with dto/ (freezed request/response)
│   ├── dependencies/             # injection.dart (getIt) + modules/ (local_data, remote_data, repository, service)
│   ├── general_helpers/          # extensions/ (context.ds(), context.isTablet, context.l10n, String) and utils/ (ShowWidgetUtil, NumberUtil...)
│   └── services/                 # ApiFetch (Dio wrapper), LocalStorage (Hive wrapper)
└── features/<feature_name>/      # One feature = one page/screen
    ├── cubit/main/               # <feature>_cubit.dart + <feature>_state.dart (part of)
    ├── repository/               # abstract <Feature>Repository + <Feature>RepositoryImpl
    └── view/
        ├── <feature>_view.dart   # Entry: imports + `part` declarations + BlocProvider
        ├── screen/               # <Feature>Screen (part of view): Scaffold + BlocListener
        ├── section/              # Private `_XxxSection` widgets (part of view)
        └── widget/               # Private feature-only widgets (part of view)
```

Other important locations: [.arch](.arch) (project scripts), [bricks/feature](bricks/feature) (mason feature template), [guide](guide) (human guides), [.vscode/launch.json](.vscode/launch.json) (flavor launch configs).

## Data flow

```text
View (BlocProvider) → Cubit → Repository (abstract + Impl) → Data source (core/data/remote|local) → Service (ApiFetch | LocalStorage)
```

- Data sources return `ApiResult<T>` = `Future<Either<BaseFailureResponse, T>>`; they catch exceptions and return `Left(BaseFailureResponse(...))`.
- Repositories depend on data sources (constructor-injected) and expose `ApiResult<T>`.
- Cubits depend on the **abstract** repository, emit `ViewState` (`initial/loading/success/error`) via `state.copyWith(...)`, own a `CancelToken` that is cancelled in `close()`, and check `if (isClosed) return;` after every `await`.
- Views create the cubit with `getIt<XxxRepository>()`; screens react with `BlocListener` and rebuild narrowly with `BlocSelector`/`BlocBuilder`.

## Commands

| Purpose | Command |
| --- | --- |
| First-time project init (app name, package, repo name, `.env`) | `dart run .arch/init.dart` |
| Clean project (flutter clean, build_runner clean, pub get, gradle clean) | `dart run .arch/clean.dart` |
| Regenerate env, freezed/json, and localizations | `dart run .arch/generate_env.dart` |
| Generate a new feature (mason) | `dart run .arch/mason_feature.dart` |
| Change app package/bundle id | `dart run .arch/package_name.dart` |
| Regenerate app icon | `dart run flutter_launcher_icons` |
| Static analysis | `flutter analyze` |
| Tests | `flutter test` |
| Run a flavor | `flutter run --flavor development` (or `staging`, `production`) |

## Non-negotiable rules

1. **Use `material_ui` / `cupertino_ui`**, not `package:flutter/material.dart` / `package:flutter/cupertino.dart`. Import `package:material_ui/material_ui.dart` for Material widgets. `package:flutter/widgets.dart`, `services.dart`, `foundation.dart` are fine.
2. **New features go through mason**: `dart run .arch/mason_feature.dart`. Never hand-copy an existing feature folder.
3. **Never remove or edit the anchor comments** `// @mason-anchor <-- Do not remove` and `// @mason-import-anchor <-- Do not remove` in [router.dart](lib/app/navigation/router.dart), [navigation_path.dart](lib/app/navigation/path/navigation_path.dart) and [repository_module.dart](lib/core/dependencies/modules/repository_module.dart). New code goes *above* them.
4. **Never edit generated files**: `*.g.dart`, `*.freezed.dart`, `lib/core/config/env/env.g.dart`, `lib/app/localizations/app_localizations*.dart`. They are git-ignored; regenerate with `dart run .arch/generate_env.dart`.
5. **Never commit `.env` or put secrets in source.** Secrets go to `.env` → `Env` (envied, obfuscated) → `Config`.
6. **Register every injectable class in the matching get_it module** (`lib/core/dependencies/modules/`), as `registerLazySingleton`. Services → `service_module`, local data → `local_data_module`, remote data → `remote_data_module`, repositories → `repository_module`.
7. **Use the design system instead of raw values**: `context.themePadding` / `context.themeMargin` / `context.themeBorder` / `context.themeFont`, `ThemeShadow`, `AssetColors`, `Gap`, `context.ds(value)` for any other size (e.g. `Gap.height(context.ds(20))`), `context.isTablet` for tablet layouts, `TextBase`/`ButtonBase` and other atoms. Sizing is `BuildContext`-based (scales with `MediaQuery` width against `ThemeDeviceDimension`, so it follows rotation/fold): the legacy `16.ds` num extension and `ScreenSizeUtil` no longer exist, and the old static `ThemePadding.pa16` / `ThemeFonts.h4Bold` access does not compile. Support both light and dark mode.
8. **No hard-coded user-facing strings in new UI**: add keys to every `app_<lang>.arb` and use `context.l10n.<key>`.
9. **Pin exact package versions** in `pubspec.yaml` (no `^`), matching the existing style.
10. Keep feature-private widgets private (`_Name`) and wired through `part`/`part of` in `<feature>_view.dart`. Promote a widget to `lib/app/widgets/` only when it is reused across features.

## Naming conventions

- Files and folders: `snake_case`. Classes: `PascalCase`. Members: `camelCase`.
- Feature classes: `<Feature>View`, `<Feature>Screen`, `<Feature>Cubit`, `<Feature>State`, `<Feature>Repository`, `<Feature>RepositoryImpl`.
- Data sources: `<Name>Data` in `core/data/remote/<name>_data/<name>_data.dart` (or `core/data/local/...`), DTOs: `<Name>Request` / `<Name>Response` in `dto/`.
- Routes: `NavigationPath.<camelCase>` = `'/<kebab-case>'`. Route arguments: `<Name>NavigationObject` (Equatable) in `app/navigation/object/`.
- Storage keys: `StorageKey.<name>StorageKey`. Endpoints: `ApiPath.<name>Endpoint`.
- Static-only classes use a private constructor (`ClassName._();`).

## Definition of done

1. `flutter analyze` reports no new errors or warnings.
2. If you touched `.env`, freezed/json models, or `.arb` files: `dart run .arch/generate_env.dart` was run.
3. Relevant tests pass with `flutter test`, new logic has tests (see the `write-tests` skill).
4. Docs in [guide](guide) / [README.md](README.md) are updated when a workflow or included package changes.

## Skills index

Each skill is a folder in [.claude/skills](.claude/skills) containing a `SKILL.md`. Use the matching skill before starting a task it covers.

| Skill | Use when |
| --- | --- |
| [project-setup](.claude/skills/project-setup/SKILL.md) | Initializing a new project, renaming app/package, app icon, running flavors, cleaning |
| [create-feature](.claude/skills/create-feature/SKILL.md) | Adding a new page/screen (feature) with mason |
| [add-api-endpoint](.claude/skills/add-api-endpoint/SKILL.md) | Consuming a REST endpoint: ApiPath, DTO, data source, repository, cubit |
| [add-local-storage](.claude/skills/add-local-storage/SKILL.md) | Persisting key-value data with Hive (`LocalStorage`) |
| [manage-state-with-cubit](.claude/skills/manage-state-with-cubit/SKILL.md) | Writing/changing cubits, states, global cubits, and Bloc widgets |
| [add-navigation-route](.claude/skills/add-navigation-route/SKILL.md) | Routes, passing arguments, transitions, tab/shell navigation |
| [build-ui](.claude/skills/build-ui/SKILL.md) | Building screens/widgets with the atomic widgets, themes, assets and dark mode |
| [add-localization](.claude/skills/add-localization/SKILL.md) | Adding translated strings or a new language |
| [manage-environment-config](.claude/skills/manage-environment-config/SKILL.md) | `.env` keys, `Env`, `Config`, flavors, base URLs |
| [manage-dependencies](.claude/skills/manage-dependencies/SKILL.md) | Adding, swapping or upgrading pub packages and registering services in get_it |
| [write-tests](.claude/skills/write-tests/SKILL.md) | Unit, cubit and widget tests |

## Subagents index

Subagents in [.claude/agents](.claude/agents). Delegate to them for focused work; read-only agents are restricted to `Read, Grep, Glob, Bash`.

| Subagent | Role |
| --- | --- |
| [flutter-architect](.claude/agents/flutter-architect.md) | Plans features and decides where code belongs (read-only, produces a plan) |
| [flutter-feature-developer](.claude/agents/flutter-feature-developer.md) | Implements features end-to-end following the architecture |
| [flutter-ui-developer](.claude/agents/flutter-ui-developer.md) | Builds screens and widgets with the design system, l10n and dark mode |
| [flutter-test-engineer](.claude/agents/flutter-test-engineer.md) | Writes and fixes unit, cubit and widget tests |
| [flutter-code-reviewer](.claude/agents/flutter-code-reviewer.md) | Reviews changes against the template's architecture and rules (read-only) |
