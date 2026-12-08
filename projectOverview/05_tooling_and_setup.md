# 05 · Tooling & Setup (IntelliJ IDEA Ultimate)

## 🛠️ IDE: IntelliJ IDEA Ultimate — yes, you're covered

Ultimate works properly as the daily driver. Flutter/Dart are first-party
JetBrains plugins. What you get: run configs, hot reload, Flutter Inspector /
DevTools, breakpoints in Dart, pub integration — plus bundled Database Tools
(the DataGrip engine) for the SQLite file.

### What you lose vs Android Studio (and why it doesn't matter)

| Missing in Ultimate | Impact |
|---|---|
| AVD Manager GUI | Barely — use `flutter emulators` + `avdmanager` CLI |
| SDK Manager GUI | Barely — CLI works, fiddlier first time |
| APK Analyzer / Layout Inspector / XML preview | None — not used for Flutter apps |

**Hybrid escape hatch:** if the SDK setup fight gets annoying, install Android
Studio but *only ever open it for SDK Manager + AVD Manager*, then close it.
Ultimate stays your daily driver.

## 🔌 One-time setup

### 1. IntelliJ Ultimate plugins
- Settings → Plugins → install **Flutter** (pulls in Dart automatically). Restart.

### 2. Flutter SDK + toolchain (Windows)
```powershell
winget install Git.Git
winget install Microsoft.VisualStudio.2022.BuildTools
#   ^ requires the "Desktop development with C++" workload — MANDATORY
#   (free Build Tools, NOT full Visual Studio)
# Download Flutter from docs.flutter.dev, unzip, add to PATH. Restart shell.
flutter doctor
```

### 3. Android SDK (Ultimate doesn't bundle it)
```powershell
# Install Android cmdline-tools, then accept licences:
sdkmanager "platform-tools" "build-tools;34.0.0" "platforms;android-34" "emulator"
flutter config --android-sdk "C:\Users\you\AppData\Local\Android\Sdk"
flutter doctor
```

### 4. Emulator via CLI (no GUI needed)
```powershell
flutter emulators --create --name cozy_phone
flutter emulators --launch cozy_phone
```

### 5. Build commands
```powershell
flutter build windows --release
# → build\windows\x64\runner\Release\  ← THE WHOLE FOLDER, not just the .exe
#   (needs its dll bundle + data/ assets — zip the lot or it won't run elsewhere)

flutter build apk --release
# → build\app\outputs\flutter-apk\app-release.apk
```

## 📱 Android device (physical phone)

- Settings → About phone → tap **Build number** 7× → Developer options → **USB debugging** on.
- `flutter devices` → confirm it shows → `flutter run`.
- **Debug vs Release:** release builds need signing (see keystore below).
  Android 13+ will warn "unknown source" when sideloading — allow once.
- **OEM battery killers** (Xiaomi/Samsung/Huawei) aggressively kill background
  services — *including our audio foreground service (ticket D4)*. Whitelist
  the app in battery settings. Real support headache, plan for it.

### Keystore (required for release APKs)
```powershell
keytool -genkey -v -keystore cozy-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias cozy
```
Then configure signing in `android/key.properties` (keep the .jks OUT of git).

## ⚠️ Windows-specific gotchas

- **SmartScreen** will flag an unsigned `.exe`. Either code-sign, or accept
  "More info → Run anyway" for personal use.
- **WebView2** is preinstalled on Win11 — no concern for us.
- **Shader compilation** via Impeller on Windows desktop is less battle-tested
  than Android. If a shader misbehaves on desktop, that's suspect #1.
  → 30-minute spike in M0, don't discover this in M4.

## 🧪 Dev dependencies

```yaml
dev_dependencies:
  flutter_lints: ^4
  custom_lint:        # architecture enforcement
  drift_dev:          # SQLite codegen
  build_runner:
  mocktail:
```

- **`build_runner`**: run `dart run build_runner watch -d` in a second terminal —
  regenerates drift DB code on save.
- **Custom lint rule (worth 20 minutes):** forbid `package:flutter/` imports
  inside `lib/domain/`. The pure-Dart architecture rule, enforced by tooling
  instead of willpower.
- **Gherkin tickets** (in `03_jira_board_gherkin`) are already shaped for
  `integration_test` mapping later.

## 🎨 Shader preview harness (build in M0)

A tiny debug route that renders one `.frag` file full-screen:

```dart
// Iterate: edit shader → hot reload → see it. No app boot needed.
// Route: /debug/shader?name=cottage
```

Why: no IDE (Ultimate or otherwise) has proper GLSL support. A harness beats
any plugin for shader iteration speed.

## 💚 Ultimate bonus: Database Tools

Open the live SQLite file directly — full SQL inspection, query history,
schema browsing. No extra tool.

- Windows DB path: `%APPDATA%\<your.app.id>\cozy_todo.db`
- Perfect for eyeballing `dueDate` / `completedAt` behaviour (carry-forward
  verification at 2am, ticket B9).
