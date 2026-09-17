Features

```md
# Features

## Referee Search

The referee workflow is primarily contained in the `ui/referee` package, including:

- `RefereeSearchFragment.kt`
- `RefereeSearchViewModel.kt`

This screen is responsible for the search and selection process used in the app’s referee-related workflow.

## Settings and Configuration

The settings area is located in `ui/settings` and includes:

- `SettingsFragment.kt`
- `SettingsViewModel.kt`

This module handles app configuration, user preferences, and organization-level settings used by the rest of the system.

## Organization Management

The app waits for a selected organization from shared preferences:

- `selected_org_id`

This organization ID is then used to subscribe to real-time data and monitor organization status.

## Local Printer Workflow

The core printing flow is driven by `MainActivity.kt`:

- listens for incoming print jobs
- checks whether a local printer is configured
- sends jobs to the printer
- updates the Firestore job status
- handles failures and stale statuses

## Data Layer

The repository layer is built around `FirestoreRepository` and sits under:

- `data/repository`
- `data/model`

This layer provides access to print jobs, organization data, and status updates used throughout the app.

## Background Monitoring

The app includes a watchdog-style monitoring system:

- checks organization `printerStatus`
- detects stale `PRINTING` states
- resets status back to idle after timeout

This helps prevent the system from getting stuck in a printing state.