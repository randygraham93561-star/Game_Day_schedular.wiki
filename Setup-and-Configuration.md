# Setup and Configuration

## Prerequisites

Before running the app, make sure you have:

- Android Studio
- Kotlin support
- Android SDK configured
- Firebase project connected to the app
- Local network printer configured if using the print feature

## Firebase setup

The app includes:

- `app/google-services.json`

This file is required for Firebase connectivity. Ensure that the project is configured to match your Firebase app registration.

## Organization configuration

The app stores organization preferences using shared preferences:

- `GDS_PREFS`
- `selected_org_id`

The selected organization ID is required before the app begins listening for print jobs and monitoring status.

## Printer configuration

The app reads the printer information from the selected organization record, including:

- `printerIp`
- `printerSettings`

If the printer IP is empty, the app logs an error and resets the organization status.

## Runtime behavior

Once configured, the app will:

- wait for organization selection
- monitor Firestore for new print jobs
- send jobs to the local printer
- update job status to `Processing`, `Completed`, or `Failed`
- reset stale organization states after timeout

## Recommended setup checklist

- Verify Firebase project connection
- Confirm organization is selected in app settings
- Ensure printer IP is configured
- Check Firestore rules and data structure
- Test print job creation and completion flow
- Validate watchdog reset behavior during stalled jobs