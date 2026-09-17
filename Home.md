Welcome to the Game_Day_schedular wiki!

# Game Day Scheduler

Game Day Scheduler is an Android app built in Kotlin for managing game-day operations, referee coordination, scheduling workflows, and local print processing.

## Purpose

This app helps organizations manage:

- referee search and assignment activities
- game-day workflow tracking
- local printer communication
- cloud-driven print jobs through Firebase/Firestore
- organization-level configuration and settings

## Main features

- Referee search workflow
- Organization-based app configuration
- Real-time print job processing
- Local printer integration using organization printer settings
- Firebase/Firestore data synchronization
- Stale print status recovery and watchdog monitoring

## App flow

The app starts in `MainActivity`, waits for an organization to be selected, and then begins listening for:

1. New print jobs from Firestore
2. Organization status changes
3. Printer activity and stale status recovery

Once a print job is detected, the app checks the configured printer IP, sends the job to the local printer, updates the print status, and resets the organization state when processing completes.

## Repository structure

```text
Game_Day_schedular/
├── app/
│   ├── src/main/java/com/sports/gamedayschedular/
│   │   ├── MainActivity.kt
│   │   ├── data/
│   │   │   ├── model/
│   │   │   └── repository/
│   │   ├── ui/
│   │   │   ├── org/
│   │   │   ├── referee/
│   │   │   ├── settings/
│   │   │   ├── slideshow/
│   │   │   ├── reflow/
│   │   │   └── transform/
│   │   └── util/
│   └── src/main/res/
├── build.gradle.kts
├── gradlew
├── settings.gradle.kts
└── app/google-services.json
Technology stack
Kotlin
Android app
Firebase / Firestore
Jetpack Android components
Coroutine-based async processing
Local network printer support
Notes
The app appears to be designed around an organization-based workflow, with shared preferences storing the selected organization and a central FirestoreRepository handling real-time data access.