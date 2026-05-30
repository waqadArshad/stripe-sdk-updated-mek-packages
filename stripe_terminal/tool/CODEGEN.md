# Regenerating platform API code

Run these commands **only from this directory** (`stripe_terminal/`), with the monorepo siblings present:

```
one_for_all/
one_for_all_generator/
stripe_terminal/   ← you are here
```

## Normal plugin / POS work

You do **not** need codegen. The committed generated files are:

- `lib/src/platform/terminal_platform.api.dart`
- `android/src/main/kotlin/mek/stripeterminal/api/TerminalApi.kt`
- `ios/Classes/Api/TerminalApi.swift`

## When you change the platform contract

Only if you edit `lib/src/platform/terminal_platform.dart` or `@SerializableClass` models:

```powershell
dart pub get
dart run tool/generate_api.dart
dart run build_runner build
```

## Known issue (2026-05)

With current Dart 3.8 / `analyzer` 8.1.x, `dart run tool/generate_api.dart` **exits 0 but writes empty API files** (~9 lines). That breaks the plugin.

**Do not run `generate_api.dart` until this is fixed upstream in `one_for_all_generator`.**

If you ran it accidentally, restore from git and re-apply the 5.x patches:

```powershell
git checkout HEAD -- lib/src/platform/terminal_platform.api.dart android/src/main/kotlin/mek/stripeterminal/api/TerminalApi.kt ios/Classes/Api/TerminalApi.swift
# then re-apply PR #143/#148 generated-file patches from the upgrade branch
```

Success check: `terminal_platform.api.dart` should be **800+ lines**, not ~9.
