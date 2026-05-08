# cuentas09 — Privacy Policy

_Last updated: 2026-05-08_

cuentas09 ("the app", "we") is built by Otoniel Velez as a personal-finance helper that tracks bill due dates, credit-card statements, and subscriptions. This page describes exactly what data the app touches and what it does not.

## Summary

- We do **not** operate a server.
- We do **not** collect, transmit, sell, or share your data with anyone.
- All your data lives **on your device** and, optionally, in **your private iCloud account**.
- The only network requests the app makes are to **Apple iCloud** (for sync) and, if you opt in, to **Google's Gmail API** (to read messages from a Gmail mailbox **you connect**).

## Data the app reads

### 1. Email messages (Gmail) — only if you connect a Gmail account

If you tap **Settings → Email accounts → Connect a Gmail account** and authorize Gmail access, the app uses the OAuth scope `https://www.googleapis.com/auth/gmail.readonly` to read messages from your inbox.

For each message it reads, the app extracts:
- Sender address and name
- Subject line
- Message snippet and body text
- Date received

It uses these fields locally on your device to detect bill statements, subscription renewals, and credit-card payments. **No email content is ever uploaded or shared.** All processing happens on-device.

You can revoke access at any time:
- Inside the app: **Settings → Email accounts → ⋯ → Disconnect**
- On Google: https://myaccount.google.com/permissions

### 2. Account data you enter manually

Names, amounts, due dates, currencies, notes, and any details you add or edit yourself. Stored locally in SwiftData and (if iCloud is enabled on your device) in your private CloudKit container — visible only to you, on devices signed into your Apple ID.

### 3. Authentication tokens

Gmail OAuth refresh and access tokens are stored in your device's **Keychain** (encrypted, never leaves your device).

## Data the app does NOT collect

- No analytics
- No crash telemetry
- No advertising identifiers
- No location
- No contacts
- No microphone, camera, or photo library access
- No tracking across other apps or websites

## How your data is used

Strictly to provide the app's features:
- Detect bills, statements, and subscriptions in your connected mailbox
- Notify you of upcoming payment due dates via local notifications
- Sync your accounts between your own Apple devices via CloudKit (private database)

Your data is never used for any other purpose, including advertising or analytics.

## Compliance with Google API Services User Data Policy

cuentas09's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the **Limited Use** requirements. The app reads Gmail messages only to detect bills and subscriptions for the user; messages are not transferred off-device, are not used for advertising, are not used to train models, and are not read by any human.

## Data retention and deletion

- All app data is stored **on your device** and (optionally) in **your private iCloud**.
- To delete all app data: uninstall the app and revoke iCloud storage in **Settings → Apple ID → iCloud → cuentas09 → Delete data from iCloud**.
- To revoke Gmail access: see "Email messages (Gmail)" above.

Because we do not have servers, we do not retain copies of your data outside your devices.

## Children

cuentas09 is not directed at children under 13 and does not knowingly collect data from them.

## Changes to this policy

If this policy changes, the updated version will be published at the same URL with a new "Last updated" date.

## Contact

Questions or concerns about this policy:

**Otoniel Velez**
otonielvelez@gmail.com
