# Unsaid

**An intelligent personal assistant that turns thoughts into actions.**

Unsaid is an Android app that lets you type or speak your thoughts naturally. The app reads them and organizes them into tasks, events and notes, with a category, a priority and a deadline. You review everything before it is saved. The AI suggests; you decide.

## Features
- **Thought capture:** type or speak what is on your mind
- **AI organizing:** Google Gemini splits a thought into separate items (Task, Event or Note) with category, priority and date
- **Offline backup:** if there is no internet or the AI fails, a built-in rule-based parser does the same job
- **Date understanding:** words like "tomorrow", "Friday" and "next Monday" become real dates
- **Review screen:** edit, change the date, remove or approve every item before saving
- **My Tasks:** filter by category, search, tick tasks off, delete
- **History:** every saved thought, searchable, and can be organized again
- **Reminders:** a notification when a task is due
- **Daily summary:** an 8:00 PM notification with pending, overdue and upcoming tasks
- **Insights:** productivity ring, completion chart per day, week or month, category breakdown and a weekly summary
- **Settings:** switch reminders, cloud AI and the daily summary on or off, and clear all data
- **Offline-first:** all data stays on the phone, and no account is needed

## Screens
Splash, Home, Capture, Review, My Tasks, History, Insights and Settings, with a shared bottom navigation bar.

## Technologies
- Java and XML (Android Studio)
- Room database for local storage
- Google Gemini API for AI processing, with a rule-based offline parser
- Android speech recognition for voice input
- AlarmManager and notifications for reminders
- Material Design 3 with a custom dark "Dusty Rose" theme
- Minimum Android version: 7.0 (API 24)

## Running the project
1. Open the project in Android Studio and let Gradle sync.
2. To use the cloud AI, create a free key in Google AI Studio and add this line to `local.properties`: `GEMINI_API_KEY=your-key-here`
3. Run the app on an emulator or an Android phone.

`local.properties` is ignored by Git, so the key is never uploaded. Without a key, Unsaid still works, using the offline parser.

## Documents
- Software Requirements Specification (SRS), including the use case diagram and Gantt chart
- Design Document, with the data flow, class, sequence and activity diagrams

## Project Info
- **Student:** [FATIMA AZHAR]
- **Course:** [MOBILE APP DEVELOPMENT]
- **Semester:** [5th SEMESTER]
- **Instructor:** [SIR BILAL]

## Status
Version 1.0, completed for semester submission.

## Future work
User accounts with cloud sync, automatic backup plans for missed tasks, alternative scheduling, and what-if task simulations.
