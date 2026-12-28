---
name: create-feature
description: Create a new feature (one page/screen) in the Arch Flutter template using the mason brick via `dart run .arch/mason_feature.dart`, then wire it up (repository data source, route, cubit logic, UI). Use whenever the user asks for a new page, screen, or feature module.
---

# Create a feature

In this template a **feature = one page/screen** (e.g. `sign_in`, `order_list`, `profile`). Each feature lives in `lib/features/<feature_name>/` and owns its cubit, repository and view.

## 1. Generate with mason (always)

Never copy an existing feature folder by hand. Use the generator:

```bash
dart run .arch/mason_feature.dart
```

It asks `What is the feature name?`. Any text is normalized to `snake_case` (`Order Detail` → `order_detail`). For non-interactive use:

```bash
printf 'order_detail\n' | dart run .arch/mason_feature.dart
```

If `mason` is not installed or the brick is not fetched yet (`.mason/` is git-ignored), set it up first:

```bash
dart pub global activate mason_cli
mason get
```

(`mason.yaml` already declares the `feature` brick from `bricks/feature`.)

### What the script generates

```text
lib/features/<name>/
├── cubit/main/<name>_cubit.dart        # <Name>Cubit with CancelToken + example methods
├── cubit/main/<name>_state.dart        # <Name>State (Equatable) with `ViewState state<Name>`
├── repository/<name>_repository.dart   # abstract <Name>Repository + <Name>RepositoryImpl (uses DemoData)
└── view/
    ├── <name>_view.dart                # imports + part directives + MultiBlocProvider
    ├── screen/<name>_screen.dart       # <Name>Screen: MultiBlocListener + Scaffold
    ├── section/app_bar_section.dart    # _AppBarSection
    ├── section/body_section.dart       # _BodySection
    └── widget/sample_widget.dart       # _SampleWidget
```

And it automatically edits (at the mason anchors):

- `lib/core/dependencies/modules/repository_module.dart` - import + `getIt.registerLazySingleton<<Name>Repository>(() => <Name>RepositoryImpl(demoData: getIt<DemoData>()))`
- `lib/app/navigation/path/navigation_path.dart` - `static String <name> = '/<name-kebab>';`
- `lib/app/navigation/router.dart` - import + `GoRoute(path: NavigationPath.<name>, builder: ... <Name>View())`

Do not touch the `// @mason-anchor <-- Do not remove` / `// @mason-import-anchor <-- Do not remove` comments.

## 2. Replace the demo wiring

The generated repository depends on `DemoData` as a placeholder.

1. Create/choose the real data source (see `add-api-endpoint` or `add-local-storage` skills).
2. Change `<Name>Repository` methods and `<Name>RepositoryImpl` constructor to use it.
3. Update the registration in `repository_module.dart` to inject the real data source, e.g. `<Name>RepositoryImpl(orderData: getIt<OrderData>())`.
4. Remove the example methods (`exampleChangeState`, `exampleFetchApi`) from the cubit once replaced, and rename `state<Name>` if a clearer name fits (keep the `ViewState` type).

If the feature has no data at all (static page), keep a minimal repository so the structure stays consistent.

## 3. Build the logic and UI

- State & cubit rules: `manage-state-with-cubit` skill.
- UI rules (sections, widgets, themes, l10n): `build-ui` skill.
- Route arguments / transitions / tabs: `add-navigation-route` skill.

Structure rules for the view:

- `<name>_view.dart` holds **all imports** and `part` directives; files in `screen/`, `section/`, `widget/` start with `part of '../<name>_view.dart';` and declare no imports.
- Sections are private (`_XxxSection`) and composed by the screen; small private widgets go in `widget/`.
- Add every new section/widget file as a `part` in `<name>_view.dart`.

## 4. Navigate to it

```dart
context.push(NavigationPath.orderDetail);
// or with arguments
context.push(NavigationPath.orderDetail, extra: OrderDetailNavigationObject(id: id));
```

## 5. Verify

```bash
flutter analyze
flutter test
```

Reference implementation: `lib/features/demo_feature/`.
