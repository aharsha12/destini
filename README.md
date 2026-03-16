# Destini Challenge (Flutter)

> A polished “choose your own adventure” demo app built to demonstrate clean architecture, state management, and branching story navigation in Flutter.

---

## ✅ Overview

Destini is a small Flutter application that presents a story in which the user makes choices that affect the narrative path. It is designed for clarity, simplicity, and easy extensibility.

## 🚀 Quick Start

### Prerequisites
- Flutter SDK (stable channel)
- Android Studio (Android) or Xcode (iOS)
- A device/emulator or simulator

### Run Locally

```bash
flutter pub get
flutter run
```

> Tip: Use `flutter devices` to list available targets.

---

## 📁 Project Structure

- `lib/main.dart` — app entry point and UI wiring
- `lib/story.dart` — story model
- `lib/story_brain.dart` — story progression logic

---

## ✨ Features

- Branching story paths (multiple endings)
- Minimal UI focused on narrative flow
- Easy to extend with new story nodes

---

## 🛠️ Customization

To add new story branches, update the story list in `lib/story_brain.dart` with additional `Story` objects. Each `Story` contains a prompt and two choice options.

---

## 📌 Notes

This project is intended as a simple coding challenge submission; it favors readability and maintainability over platform-specific polish.
