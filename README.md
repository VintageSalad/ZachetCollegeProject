# Zachet — Student Study Hub

**Zachet** is a cross-platform mobile application designed to help college students organize their academic life. It combines three essential tools in one place:

- 📅 **Personal schedule** with reminders
- ⏰ **Deadline tracker + Pomodoro timer**
- 👥 **Mini social network for your study group**

No external APIs, no college database access required — all data is entered manually by users. The app is fully autonomous and can be used in any educational institution.


   🚀 Features

   1. Schedule Manager
- Add, edit, and delete classes (day, time, subject, room, teacher)
- Weekly view with current/next class highlight
- Push notifications before class starts (customizable time)

   2. Deadlines & Pomodoro Timer
- Create tasks with due dates and subjects
- Mark tasks as completed
- Automatic notifications for upcoming deadlines
- Built-in Pomodoro timer (25 min work / 5 min rest) with session statistics

   3. Group Social Network
- Create a study group and get an invite code
- Join existing groups by code
- Post text and images to the group feed
- Like and comment on posts
- Member list

   4. Common
- Email/password authentication (Firebase Auth)
- User profile with name and photo
- Push notifications for class reminders, deadlines, and new posts


  🛠 Tech Stack

| Component | Technology |
|-----------|------------|
| Frontend | React Native (Expo) |
| Language | TypeScript |
| Backend | Firebase (Auth, Firestore, Storage, FCM) |
| Navigation | React Navigation 6 |
| State Management | React Context + Hooks |


 📱 Platforms

- iOS (11.0+)
- Android (8.0+)


🔧 Installation & Setup

   Prerequisites
- Node.js (v18 or later)
- Expo CLI (`npm install -g expo-cli`)
- A Firebase project (free tier is fine)

    Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/zachet.git
   cd zachet
