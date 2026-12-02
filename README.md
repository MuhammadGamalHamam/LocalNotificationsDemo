# LocalNotificationsDemo

> A demo of local notifications - show now, schedule, repeat every minute, with sound and big picture, with tap handling - built with Flutter and flutter_local_notifications.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Notifications](https://img.shields.io/badge/Notifications-Local-FFCA28)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A demo app for local notifications with 5 buttons: show one now, schedule one in 3 seconds, repeat one every minute, show one with sound, and show one with a big picture. Tapping any notification opens a screen showing its payload.

## Features

- Show a notification now
- Schedule a notification (3 seconds later)
- Repeat a notification every minute
- Show a notification with sound
- Show a notification with a big picture
- Tap handling: tapping a notification opens a screen showing its payload
- Dark theme with yellow accents

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.18.6 <3.0.0`) |
| Notifications | `flutter_local_notifications` 12.0.4 |
| Other | `cupertino_icons` 1.0.2, `flutter_lints` 2.0.0 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/LocalNotificationsDemo.git
cd LocalNotificationsDemo
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart               # Entry point, dark theme, home: LocalNotifications
  local_notifications.dart  # 5 notification demos + tap handling
  destination_screen.dart   # Tap destination: shows the notification payload
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
