# Privacy Policy for Lineage

**Last Updated: April 2026**

## Overview

Lineage ("the Extension") is a Chrome extension that helps you trace and replay the revision history of your Google Docs. We are committed to protecting your privacy.

## Data Collection and Storage

### What We Do
- **Local Storage Only**: Lineage stores all revision history data locally on your device using your browser's IndexedDB database
- **No Transmission**: We do NOT transmit, upload, or send any document data to external servers
- **No Accounts Required**: Lineage requires no login, registration, or account creation
- **No Analytics**: We do NOT collect analytics, usage data, or tracking information

### What Data Is Stored
When you open a Google Doc with Lineage installed, we store:
- Document title
- Revision operations (character insertions/deletions)
- Timestamps of changes
- Author information (names, email addresses visible in the Google Doc)
- Generated snapshots for playback

All this data is stored locally in your browser's IndexedDB database under the `freedraft_db` database.

### Data Accessibility
- Data is accessible only to you on your device
- Data persists until you manually clear your browser's IndexedDB storage
- Closing the browser does not delete this data

## Permissions We Request

### `storage`
Used to save extension settings and configuration locally.

### `scripting`
Used to inject the extension's UI and extract the authentication token needed to communicate with Google Docs API endpoints.

### `tabs`
Used to detect which tab contains the Google Doc and to open the playback viewer in a new tab.

### Host Permission: `https://docs.google.com/*`
We access only Google Docs pages to:
- Extract your authentication token (for revision history API calls)
- Inject the extension UI
- Fetch revision data directly from Google Docs servers

All communication with Google Docs uses your existing authentication—we never store your Google password or credentials.

## Google Docs API

Lineage communicates directly with Google Docs' official revision history API endpoints:
- `/revisions/tiles` - for metadata
- `/revisions/load` - for complete revision history

These requests use your existing Google Docs authentication. Google's privacy policy applies to this communication: https://policies.google.com/privacy

## Data Deletion

You can delete all Lineage data by:
1. Opening Chrome DevTools (F12) on any page
2. Go to Application → Storage → IndexedDB
3. Delete the `freedraft_db` database

Or clear all browser data:
1. Chrome Settings → Privacy and Security → Clear Browsing Data
2. Select "Cookies and other site data"
3. Choose time range and clear

## Third Parties

Lineage does not use:
- Third-party analytics services
- Advertising networks
- Crash reporting services
- Any external trackers

## Changes to This Policy

We may update this privacy policy as the Extension evolves. We will notify users of significant changes through the Chrome Web Store listing.

## Contact

For privacy concerns or questions, please open an issue on the Lineage project repository.

## Compliance

Lineage complies with:
- Google Chrome Web Store policies
- GDPR (as applicable - no personal data transmitted)
- CCPA (as applicable - no personal data collected)

---

**Summary**: Your document data never leaves your device. Lineage runs entirely offline after downloading revision history from Google Docs using your own authentication.
