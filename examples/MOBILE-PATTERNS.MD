# Mobile Patterns (React Native / Expo)

Sanitized, copy-ready patterns for toasts, haptics, push/live notifications, onboarding, and long-press icon help.

## 1. Toast Store (Max 3 Stacked)

```ts
import { create } from "zustand";

export type ToastKind = "info" | "success" | "error";

export interface ToastAction {
  label: string;
  onPress: () => void;
}

export interface ToastItem {
  id: number;
  message: string;
  kind: ToastKind;
  durationMs: number;
  action: ToastAction | null;
}

export const MAX_TOASTS = 3;

interface ToastState {
  toasts: ToastItem[];
  show: (message: string, kind?: ToastKind, durationMs?: number, action?: ToastAction | null) => void;
  dismiss: (id: number) => void;
}

let nextId = 0;

export const useToastStore = create<ToastState>((set) => ({
  toasts: [],
  show: (message, kind = "info", durationMs = 4000, action = null) => {
    nextId += 1;
    const item: ToastItem = { id: nextId, message, kind, durationMs, action };
    set((state) => ({ toasts: [...state.toasts, item].slice(-MAX_TOASTS) }));
  },
  dismiss: (id) =>
    set((state) => ({ toasts: state.toasts.filter((t) => t.id !== id) })),
}));
```

## 2. Haptics / Vibration (Best-Effort)

```ts
import * as Haptics from "expo-haptics";

export const triggerSuccessHaptic = (enabled: boolean) => {
  if (!enabled) return;
  Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success).catch(() => {});
};
```

## 3. Push Notifications & Live Surfaces (Android + iOS Dynamic Island)

- **Scheduled/Local Alerts (`expo-notifications`):** Check permissions, create an Android notification channel, and cancel any previous alert with the same ID before scheduling.
- **Persistent Live Updates:**
  - **Android:** Register a foreground service and post a silent ongoing notification (`AndroidImportance.LOW`, `vibration: false`).
  - **iOS:** Dynamic Island / Lock Screen live updates require an ActivityKit Live Activity widget extension (e.g., `expo-widgets`). Guard with `Platform.OS === "android"` until the iOS widget extension exists.

```ts
import * as Notifications from "expo-notifications";
import { Platform } from "react-native";

const CHANNEL_ID = "alerts";

export const scheduleAlert = async (seconds: number, title: string, body: string) => {
  const perm = await Notifications.getPermissionsAsync();
  if (!perm.granted) {
    const req = await Notifications.requestPermissionsAsync();
    if (!req.granted) return;
  }
  if (Platform.OS === "android") {
    await Notifications.setNotificationChannelAsync(CHANNEL_ID, {
      name: "Alerts",
      importance: Notifications.AndroidImportance.DEFAULT,
    });
  }
  await Notifications.scheduleNotificationAsync({
    content: { title, body, sound: true },
    trigger: {
      type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
      seconds: Math.max(1, seconds),
      channelId: CHANNEL_ID,
    },
  });
};
```

## 4. Long-Press Icon Help (`HelpTouchable`)

```tsx
import type React from "react";
import { TouchableOpacity, type TouchableOpacityProps } from "react-native";

export interface HelpContent {
  label: string;
  description: string;
}

interface HelpTouchableProps extends TouchableOpacityProps {
  help?: HelpContent | null;
  onShowHelp?: (help: HelpContent) => void;
}

export const HelpTouchable: React.FC<HelpTouchableProps> = ({
  help,
  onLongPress,
  onShowHelp,
  delayLongPress = 500,
  ...rest
}) => (
  <TouchableOpacity
    {...rest}
    delayLongPress={delayLongPress}
    accessibilityLabel={rest.accessibilityLabel ?? help?.label}
    onLongPress={(e) => {
      if (help && onShowHelp) onShowHelp(help);
      onLongPress?.(e);
    }}
  />
);
```

## 5. Onboarding Flow

- Render a horizontal `FlatList` of slides, followed by a permissions step.
- Persist `onboarded: true` **before** calling `router.replace("/")` so an interrupted transition never restarts onboarding.
