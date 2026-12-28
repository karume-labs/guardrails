# React Native / Expo Projects

- **No editing native Android and iOS folders directly.** Direct modifications to the `android/` and `ios/` directories are strictly banned.
- When native configuration or dependency linking is needed, use Expo plugins via `app.json` (or `app.config.ts`), or create custom Expo config plugins.
- Rely on Continuous Native Generation (CNG) to manage the native directories.

## Mobile UX Patterns (see `examples/MOBILE-PATTERNS.MD`)

- **Toasts:** Use a non-blocking toast store (max 3 stacked, auto-dismiss, optional action button) for quiet state changes.
- **Haptics / Vibration:** Gate `expo-haptics` behind user preference and wrap in `.catch(() => {})` so haptics remain best-effort.
- **Push & Live Notifications:**
  - Local/scheduled alerts: use `expo-notifications` with explicit permission checks and Android channel setup.
  - Persistent live updates: on Android use a silent foreground-service notification (`AndroidImportance.LOW`, `vibration: false`); on iOS, Dynamic Island / Lock Screen live updates require an ActivityKit Live Activity widget extension (no-op on iOS until that target exists).
- **Onboarding:** Multi-slide `FlatList` followed by a permissions step; persist `onboarded: true` *before* navigating away.
- **Long-pressing icons:** Wrap icon buttons in a shared `HelpTouchable` (`delayLongPress={500}`) that displays the icon's name and description on long press and exposes accessibility actions.
