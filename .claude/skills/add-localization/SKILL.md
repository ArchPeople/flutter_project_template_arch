---
name: add-localization
description: Add or change translated strings and languages in the Arch Flutter template using flutter_localizations + intl ARB files in lib/app/localizations, generate with `dart run .arch/generate_env.dart`, use via `context.l10n`, and switch language via LocaleCubit. Use for i18n, l10n, translation, copywriting or new language tasks.
---

# Add localization

Config: `l10n.yaml` (template `app_en.arb`, output class `AppLocalizations`, `nullable-getter: false`). Files: `lib/app/localizations/app_<lang>.arb`. Only `.arb` files are committed; `app_localizations*.dart` are generated and git-ignored - never edit them.

## Add a string

1. Add the key to the template `app_en.arb` (camelCase key). Add an `@key` block when the string has placeholders or needs a description:

```json
"orderCount": "{count, plural, =0{No orders} =1{1 order} other{{count} orders}}",
"@orderCount": {
  "description": "Number of orders on the order list page",
  "placeholders": { "count": { "type": "int" } }
}
```

2. Add the same key to **every** other `app_<lang>.arb` (for example `app_fr.arb`) with a translation. If you can't translate reliably, still add the key (copy the English text) and tell the user it needs translation.
3. Generate:

```bash
dart run .arch/generate_env.dart
```

4. Use it:

```dart
import 'package:<package_name>/core/general_helpers/extensions/localization_extension.dart';

TextBase(label: context.l10n.orderCount(orders.length));
```

## Add a language

1. Create `lib/app/localizations/app_<code>.arb` with `"@@locale": "<code>"` and all keys from `app_en.arb` translated.
2. Run `dart run .arch/generate_env.dart`. `AppLocalizations.supportedLocales` picks it up automatically.
3. Offer a way to switch: `context.read<LocaleCubit>().setLocale(const Locale('<code>'));` (`LocaleCubit` is global, provided in `main.dart`; `locale == null` means follow the device).
4. Update the supported languages list in `guide/how-to-add-locale.md`.

## Rules

- Keys: camelCase, descriptive of meaning not location (`confirmButtonLabel`, not `button1`).
- Never concatenate translated fragments; use placeholders/plurals/selects.
- Do not translate keys, placeholders or ICU syntax.

## Verify

```bash
dart run .arch/generate_env.dart
flutter analyze
```
