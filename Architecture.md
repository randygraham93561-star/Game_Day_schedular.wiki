# Architecture

## Overview

This project follows a layered architecture that separates:

- UI screens
- ViewModels
- Repository logic
- Data models
- Local printer interaction

## Main app entry point

The primary entry point is:

- `app/src/main/java/com/sports/gamedayschedular/MainActivity.kt`

This class initializes the app, sets up the binding, instantiates `PrinterManager`, and triggers the system listener flow.

## Data flow

The app’s core runtime flow is:

1. User selects an organization
2. Shared preferences store the selected organization ID
3. `MainActivity` starts listeners for print jobs and organization status
4. `FirestoreRepository` streams job and org updates
5. Print jobs are processed locally
6. Print status is updated in Firestore
7. Stale statuses are reset automatically

## UI structure

The main UI packages are:

- `ui/referee` — referee-related workflows
- `ui/settings` — configuration and preferences
- `ui/org` — organization-related screens or logic
- `ui/slideshow` — slideshow or display functionality
- `ui/reflow` — workflow / reflow operations
- `ui/transform` — transformation or process-related UI

## Repository and model responsibilities

The data layer is organized to keep app logic separate from screen logic:

- `data/model` — model classes
- `data/repository` — Firestore access and data retrieval logic
- `util` — helpers and system utilities

## Local printer integration

The app uses `PrinterManager` to communicate with a local network printer. This allows the app to act as a local print monitor or executor that receives Firebase-triggered tasks and completes them on a local machine.

## Watchdog logic

A key reliability feature is the watchdog logic:

- if printer status remains `PRINTING` too long
- the app performs a forced reset
- the organization state returns to idle
- the system becomes ready for the next print cycle