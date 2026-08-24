# Delete SEALD Identity and Data

Last updated: August 2026

Users can delete their SEALD identity and related data from inside the app.

## In-App Deletion

Open SEALD and go to:

```text
Privacy & Security -> Delete SEALD identity and data
```

The app will ask for confirmation before deletion.

## What Deletion Does

Deleting a SEALD identity removes this device identity and may make messages addressed to it impossible to recover.

The deletion flow is designed to remove or schedule deletion of:

- SEALD ID and public key.
- Auth token hash.
- Expo push token.
- Messages associated with the identity where technically and legally appropriate.
- Block relations involving the identity.
- Report metadata involving the identity where appropriate.
- Local private key, local auth token, saved local identities, local send counters, and local Terms acceptance state.

## What Deletion Does Not Do

Deleting a SEALD identity does not delete the user's Google Play purchase record. A SEALD Pro lifetime purchase may remain restorable through Google Play after reinstalling or creating a new SEALD identity.

## Retention Notes

Some data may remain briefly in backups, infrastructure logs, or provider systems according to operational retention. Logs should not contain plaintext, encrypted message blobs, private keys, raw auth tokens, or full push tokens.

## Need Help?

Use the support contact listed on the Google Play store listing until a dedicated SEALD support address is configured here.
