---
name: build-ui
description: Build screens, sections and widgets in the Arch Flutter template using its design system - atomic widgets (atoms/molecules/organisms), context-based Theme tokens (context.themePadding/themeMargin/themeBorder/themeFont, ThemeShadow), AssetColors/AssetImages, responsive `context.ds(value)` sizing and `context.isTablet`, dark mode via SystemModeCubit, dialogs/bottom sheets via ShowWidgetUtil, and material_ui imports. Use for any UI, layout, styling, theming, asset or widget task.
---

# Build UI

## Imports

- Material widgets: `import 'package:material_ui/material_ui.dart';` (Cupertino: `package:cupertino_ui/cupertino_ui.dart`). **Do not** import `package:flutter/material.dart` or `package:flutter/cupertino.dart`.
- In a feature, all imports go in `<feature>_view.dart`; `screen/`, `section/`, `widget/` files are `part of` it.

## Where widgets go

| Kind | Location |
| --- | --- |
| Feature screen | `lib/features/<f>/view/screen/<f>_screen.dart` (`<F>Screen`, Scaffold + BlocListener) |
| Feature section (a block of the page) | `lib/features/<f>/view/section/<name>_section.dart` (private `_NameSection`) |
| Feature-only small widget | `lib/features/<f>/view/widget/<name>.dart` (private `_Name`) |
| Reusable primitive (text, button, gap...) | `lib/app/widgets/atoms/<name>/<name>_base.dart` |
| Reusable combination of atoms | `lib/app/widgets/molecules/` |
| Reusable complex block | `lib/app/widgets/organisms/` |

Promote a widget to `lib/app/widgets/` only when a second feature needs it.

## Design tokens (use instead of raw numbers/colors)

| Need | Use | Examples |
| --- | --- | --- |
| Responsive size | `context.ds(value)` (`DynamicSizeX` on `BuildContext`) | `context.ds(16)`, `Gap.height(context.ds(20))`, `width: context.ds(180)` |
| Tablet check | `context.isTablet` | `context.ds(context.isTablet ? 40 : 80)`, `context.isTablet ? fonts.h5Bold : fonts.h4Bold` |
| Padding | `context.themePadding` | `.pa16`, `.ph16`, `.pv8`, `.pt12`, `.pb24`, `.pl4`, `.pr8`, or size aliases `.paMD`, `.phLG`, `.paNull`... |
| Margin | `context.themeMargin` | `.ma16`, `.mh16`, `.mv8`, `.mt12`, `.mb24`, `.ml4`, `.mr8`, aliases `.maLG`... |
| Border radius | `context.themeBorder` | `.bc8` (all corners), `.bt16` (top), `.bb16` (bottom), `.btl8`/`.btr8`/`.bbl8`/`.bbr8`, `.radiusNull` |
| Text style | `context.themeFont` | `.h1Bold`...`.h6Regular`, `.sh1`..`.sh6`, `.bodyLgRegular`, `.bodyMdMedium`, `.bodySm*`, `.bodyXs*`, `.caption*`, `.d1`..`.d6` display, `.fs8`..`.fs96`, weights `.bold`, `.semibold`... |
| Shadow | `ThemeShadow` (static, not scaled) | `ThemeShadow.smallShadow`, `.mediumShadow`, `.largeShadow` |
| Colors | `AssetColors` | `AssetColors.black`, `.white`, `.grey`, `.red`... (add new brand colors here) |
| Images | `AssetImages` | `AssetImages.archLogoBlack` (add constants here, files in `assets/images/`) |
| Spacing widget | `Gap` | `Gap.height(context.ds(12))`, `Gap.width(context.ds(8))` |

If a token is missing, add it to the matching theme/asset class following its naming pattern rather than hard-coding a value. Scaled theme classes take the scale in their constructor, so new getters multiply by `_scale` (e.g. `EdgeInsets get pa40 => EdgeInsets.all(40 * _scale);`).

## Dynamic size

All sizing is `BuildContext`-based and lives in `lib/core/general_helpers/extensions/dynamic_size_extension.dart`:

- `context.dsScale` = screen width / design base width from `ThemeDeviceDimension.deviceWidth(width)` (360dp phone, 600dp tablet; tablet when width >= 600).
- `context.ds(value)` = `value * context.dsScale`.
- `context.isTablet` = `ThemeDeviceDimension.isTablet(width)`.
- `context.themePadding` / `themeMargin` / `themeBorder` / `themeFont` build the theme class with `dsScale`.

Because it reads `MediaQuery.sizeOf(context)`, sizes update on rotation, fold/unfold and window resize, and only widgets that depend on size rebuild. No initialization is needed.

Usage rules:

- Import `package:<package_name>/core/general_helpers/extensions/dynamic_size_extension.dart` for `ds`/`isTablet`, and the theme file (e.g. `app/themes/padding/theme_padding.dart`) for its `context.themeX` getter. In a feature, put these imports in `<feature>_view.dart`.
- Write values in design dp (from the 360/600-wide mockup) and wrap them: `context.ds(24)`, never `24.ds` or a raw `24`.
- Only call these inside `build` (or where a `BuildContext` is available); do not cache scaled values in `static`/`final` fields or `initState`.
- Widgets that use context tokens cannot be `const`; read a token once into a local when used repeatedly (`final fonts = context.themeFont;`).
- Use `MediaQuery.sizeOf(context)` / `MediaQuery.viewPaddingOf(context)` directly for raw screen size, status bar or bottom insets (do not reintroduce a global screen-size util).
- **Legacy API, do not use**: `16.ds` (num extension), `ScreenSizeUtil`, and static `ThemePadding.pa16` / `ThemeFonts.h4Bold` / `ThemeBorder.bc8` / `ThemeMargin.ma16`. Migrate them to the `context.` forms above when touching old code.

```dart
Padding(
  padding: context.themePadding.ph16,
  child: Column(
    children: [
      Gap.height(context.ds(context.isTablet ? 40 : 80)),
      Container(
        height: context.ds(40),
        decoration: BoxDecoration(
          borderRadius: context.themeBorder.bc8,
          border: Border.all(width: context.ds(1), color: AssetColors.grey),
          boxShadow: [ThemeShadow.smallShadow],
        ),
      ),
      TextBase(label: context.l10n.title, style: context.themeFont.h4Bold),
    ],
  ),
)
```

## Atoms to prefer

- `TextBase(label: ..., style: context.themeFont.h4Bold, color: ..., darkColor: ...)` instead of `Text` - handles light/dark color automatically.
- `ButtonBase(label: ..., onPressed: ..., disabled: ..., backgroundColor / backgroundDarkColor ...)` instead of raw buttons.
- `InkBase` / `Pressablebase` for tappable areas, `DialogBase` / `BottomSheetBase` through `ShowWidgetUtil.dialog`, `ShowWidgetUtil.dynamicBottomSheet`, `ShowWidgetUtil.fullScreenBottomSheet`.
- Give interactive/text atoms an `accessibilityLabel` (used for `Semantics`, handy for tests/automation).

## Dark mode

- Theme mode comes from the global `SystemModeCubit` (`state.systemMode` is a `ThemeMode`; follows platform brightness, `switchMode()` toggles).
- `ThemeData` for light/dark is in `lib/app/themes/system_mode/theme_system_mode.dart`.
- When a widget needs mode-specific colors, read `context.watch<SystemModeCubit>().state.systemMode` (or `BlocSelector`) and compare with `ThemeSystemMode.light/dark`, or use atoms that accept `darkColor`.

## Text and localization

No hard-coded user-facing strings in new UI. Add keys to the `.arb` files and use `context.l10n.<key>` (see `add-localization`). Import `core/general_helpers/extensions/localization_extension.dart`.

## Assets

1. Put files in `assets/images/` (already declared in `pubspec.yaml`; add new folders under `flutter: assets:` if needed).
2. Add a constant to `AssetImages`.
3. Custom fonts: add the files under `assets/fonts/`, declare them in `pubspec.yaml` `fonts:`, and set `fontFamily` in `ThemeFonts`/`ThemeSystemMode`.

## Checklist

- Uses `context.ds(...)`, `context.theme*` tokens and atoms, no magic numbers/colors and no legacy `.ds` / `ScreenSizeUtil` / static `Theme*` access.
- Checked at phone and tablet widths (`context.isTablet` branches).
- Works in light and dark mode.
- Strings localized.
- Rebuilds are narrow (`BlocSelector`) and widgets are `const` where possible.
- `flutter analyze` is clean.
