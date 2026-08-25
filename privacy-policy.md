# SEALD Privacy Policy

- **Effective Date:** August 2026
- **Last Updated:** August 2026

SEALD is designed for private, temporary, end-to-end encrypted messages. This policy explains what data SEALD processes and what SEALD intentionally does not collect.

## Data Controller

The data controller for SEALD is:

- **Acrospira - Luigi Belloni**
- Italy
- VAT ID: **IT04788420406**

For privacy, legal, safety, deletion, or support requests, contact: acrospira@pec.it

## What SEALD Is

SEALD is a sealed inbox for encrypted, one-shot messages. It is not a continuous chat app. It does not import phone contacts, does not require an email address or phone number, does not use advertising, and does not use advertising tracking.

## Data Minimization

SEALD is designed according to the principle of data minimization. The backend may process only the information needed to deliver encrypted messages, enforce open-once behavior, support privacy-safe notifications, process Google Play Billing entitlement, handle blocks and reports, and delete or expire data.

SEALD does not collect address book contacts, email addresses, phone numbers, precise location, browsing history, advertising identifiers, screenshots, media files, or advertising profiles.

## End-to-End Encryption

Messages are encrypted on the sender's device before they are sent. SEALD servers do not receive plaintext message content.

Private keys are stored on the user's device and are not uploaded to the backend. SEALD cannot read decrypted message content.

## Data Processed

| Data | Purpose | Retention |
| --- | --- | --- |
| SEALD ID | Pseudonymous identity and message delivery | Until the identity is active or deletion is requested |
| Public key and fingerprint | Let other users encrypt messages to the SEALD ID and verify keys | Until the identity is active or deletion is requested |
| Auth token hash | Authenticate actions for the SEALD ID without storing the raw token | Until the identity is active or deletion is requested |
| Message ID | Route a sealed message and open/delete it once | Until message deletion or cleanup |
| Sender ID and receiver ID | Minimal delivery metadata, block/report enforcement, and local sender label resolution | Until message deletion or cleanup |
| Encrypted message blob | Store encrypted content until it is opened, deleted, or expires | Unread: up to 7 days or `expires_at`, whichever comes first. Opened: deleted immediately or within 24 hours. Expired: cleanup within 24 hours |
| Message timestamps | Delivery, expiration, open-once, deletion, and cleanup | Until message deletion or cleanup |
| Expo push token | Send generic message notifications to the device | Until the identity/device is active, delete identity is requested, or Expo reports `DeviceNotRegistered` |
| Google Play Billing data | Process and restore the SEALD Pro lifetime purchase | According to Google Play records and app entitlement needs |
| Block metadata | Enforce blocked SEALD IDs | Until the block is removed or identity deletion is requested |
| Report metadata | Review abuse/safety reports without uploading plaintext by default | Up to 12 months |
| Server logs | Security, reliability, and abuse prevention | Up to 14 days. Logs must not include plaintext, encrypted blobs, private keys, raw auth tokens, or full push tokens |

## Local-Only Data

Saved identity labels stay on the device. SEALD does not upload local contact labels or a local identity list.

The backend may return a `sender_id` to the authenticated receiver. The app compares that ID against saved identities stored locally on the device. Any displayed name comes from the local device only.

## Legal Basis

Where applicable under the General Data Protection Regulation (GDPR) and other applicable privacy laws, personal data is processed only for one or more of the following purposes:

- providing the requested service;
- performing the Terms of Use;
- protecting the security and integrity of the application;
- preventing abuse and fraudulent activity;
- processing payments and restoring purchases through Google Play Billing;
- complying with legal obligations.

## Retention

SEALD keeps data only for as long as needed for the purpose described above:

- unread encrypted messages: up to 7 days or `expires_at`, whichever comes first;
- opened messages: deleted immediately or within 24 hours;
- expired messages: cleanup within 24 hours;
- push tokens: until the identity/device is active, delete identity is requested, or Expo reports `DeviceNotRegistered`;
- SEALD ID/public key: until the identity is active or deletion is requested;
- blocks: until the block is removed or identity deletion is requested;
- reports: up to 12 months, without plaintext;
- logs: up to 14 days, without plaintext, encrypted blobs, private keys, raw auth tokens, or full push tokens.

## Push Notifications

SEALD uses Expo Push Service and Firebase Cloud Messaging on Android to deliver push notifications. Notifications are generic and do not include plaintext, encrypted message bodies, sender names, contact labels, recipient IDs, fingerprints, or message previews.

Notification title:

```text
New sealed message
```

Notification body:

```text
You received a protected message
```

## Billing

SEALD Pro is a lifetime one-time purchase handled through Google Play Billing with product ID `pro_lifetime`. It is not a subscription.

The app displays the price returned by Google Play. If SEALD Pro is not available in a user's region, the app should say that it is not available there yet.

## Block and Report

SEALD may process block metadata to prevent blocked SEALD IDs from sending new messages to a receiver.

Reports upload metadata such as reporter SEALD ID, reported SEALD ID, optional message ID, reason, and timestamp. Message plaintext is not uploaded automatically.

## Delete SEALD Identity and Data

Users can request deletion from inside the app through **Privacy & Security** -> **Delete SEALD identity and data**. Deleting a SEALD identity removes this device identity and associated server-side delivery data where technically and legally appropriate.

Deleting a SEALD identity does not delete the user's Google Play purchase record. A lifetime purchase may remain restorable through Google Play.

## User Rights

Where applicable by law, users may request:

- access to their personal data;
- correction of inaccurate information;
- deletion of personal data where applicable;
- restriction or objection to processing where legally permitted.

For privacy, legal, safety, deletion, or support requests, contact: acrospira@pec.it

## Service Providers

SEALD may use:

- Render for backend hosting.
- Supabase/PostgreSQL for backend database storage.
- Expo Push Service and Firebase Cloud Messaging for Android notifications.
- Google Play Billing for Android purchases.

These providers process data only as needed for hosting, delivery, notification, storage, and payment workflows.

## Children's Privacy

SEALD is not intended for users under 18. SEALD does not knowingly collect data from minors. If we become aware that a minor has used SEALD, we may delete the related identity and data where appropriate.

## International Users

By using SEALD, users acknowledge that information may be processed in jurisdictions where infrastructure providers operate, always in accordance with applicable privacy regulations.

## Security Limits

SEALD is designed to minimize server knowledge and reduce message persistence. No app can fully protect against compromised devices, malware, external cameras, operating system vulnerabilities, or recipients who intentionally copy information after viewing it.

## Contact

For privacy, legal, safety, deletion, or support requests, contact: acrospira@pec.it

- **Acrospira - Luigi Belloni**
- Italy
- VAT ID: **IT04788420406**

## Changes

This policy may be updated periodically to reflect improvements to SEALD, legal requirements, or changes to the service. The latest version will always be published through the official SEALD Privacy Policy page.
