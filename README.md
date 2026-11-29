# 📚 AI Study Buddy

An AI-powered study companion built with **Flutter** and **Firebase**. Students can chat with an AI tutor, generate flashcards and quizzes, summarise notes, study hands-free with voice, and track their progress.

## ✨ Features

- 🤖 **AI chat tutor**: ask questions and get explanations on any topic
- 🃏 **Flashcards**: create and review flashcards
- 📝 **Quizzes**: test your knowledge with generated quizzes
- 📄 **Summariser**: turn long notes into short summaries
- 🎙️ **Voice mode**: speech-to-text input and text-to-speech answers
- 📊 **Stats & achievements**: study progress tracking with achievements
- ⭐ **Favourites**: save useful answers and cards
- 💎 **Premium**: in-app purchase upgrade
- 🔔 **Notifications**: study reminders through Firebase Cloud Messaging
- 🚀 **Onboarding**: animated first-launch screens (see [README_ONBOARDING.md](README_ONBOARDING.md))

## 🛠️ Tech stack

| Area | Tools |
|---|---|
| Framework | Flutter (Dart 3) |
| Backend | Firebase Auth, Cloud Firestore, Cloud Messaging, Analytics, Crashlytics |
| State management | Provider |
| Local storage | Hive, SharedPreferences |
| Networking | Dio, http |
| Voice | speech_to_text, flutter_tts |
| Monetisation | in_app_purchase |
| UI | flutter_animate, Lottie, confetti, staggered grid |

## 📁 Project structure

```
lib/
├── config/      # API and onboarding configuration
├── models/      # Data models
├── providers/   # State management
├── screens/     # auth, chat, flashcards, quiz, summarizer, voice, stats, premium, profile...
├── services/    # AI, achievements, progress, voice, notifications, IAP
├── utils/
└── widgets/
```

## 🚀 Getting started

```bash
git clone https://github.com/junaid4jd/ai-study-buddy.git
cd ai-study-buddy
flutter pub get
```

1. Create a Firebase project and add your Android/iOS apps (`flutterfire configure`).
2. Add your AI API key in `lib/config/api_config.dart`.
3. Run the app:

```bash
flutter run
```

## 👤 Author

**Junaid Akhtar**: Flutter Developer & AI Automation Engineer · [jsoltech.com](https://www.jsoltech.com) · [GitHub](https://github.com/junaid4jd)
