# Mi Battery Juice

Android app that displays your battery percentage as a large, prominent overlay on the lock screen.

Uses `SYSTEM_ALERT_WINDOW` ("Display over other apps") + `FLAG_SHOW_WHEN_LOCKED` so the percentage can appear even when the phone is locked.

## Features

- Large, high-contrast battery percentage
- Works on the lock screen (device-dependent)
- Persistent foreground service
- Auto-starts on boot (optional)

## Requirements

- Android 8.0+ (API 26) recommended
- "Display over other apps" permission
- Foreground service notification (required by Android)

## How to build

1. Clone the repo
2. Open in Android Studio
3. Sync Gradle
4. Run on a physical device

## How to use

1. Install the app
2. Tap **Start Overlay**
3. Grant **Display over other apps** when prompted
4. Return to the app and tap **Start Overlay** again
5. Lock your phone — the percentage should appear near the top

**Note:** Overlay behavior on the lock screen varies significantly by manufacturer (Samsung, Xiaomi, Oppo, etc. often restrict it more than stock Android).

## License

MIT
