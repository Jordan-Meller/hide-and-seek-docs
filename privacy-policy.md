# Privacy Policy

_Last updated: 2026-05-17_

This Privacy Policy describes how Hide and Seek (the "App") handles your
information. By using the App you agree to the practices described here.

## Data we collect

We collect the minimum data needed to operate the App:

- **Account**: your email address and a one-way salted hash of your
  password, managed by our authentication provider (Supabase).
- **Performance configuration**: the phone numbers you choose to "force"
  during a performance and your Twilio phone number, all stored in
  canonical E.164 form.
- **Twilio credentials**: your Twilio Account SID (stored as plaintext)
  and your Twilio Auth Token (encrypted at rest using AES inside the
  database, with the key managed by Supabase Vault). The App never reads
  the decrypted token back to your device after you save it.
- **Story content**: SMS messages sent by your audience to your Twilio
  number. These are inserted into your account's row by a server-side
  webhook and shown to you in the App.
- **Audit metadata**: short categorical tokens recording security-relevant
  events (e.g., signature-validation failures, account-deletion attempts).
  Phone numbers and story content are never included in this metadata.
- **Rate-limit metadata**: a record of recent inbound webhook attempts
  per phone number for ~10 seconds, used to drop floods.

We do not collect device identifiers, advertising identifiers,
geolocation, or analytics events of any kind.

## How data is stored

- All data lives in our Supabase Postgres database, encrypted at rest at
  the storage layer.
- Row-Level Security policies ensure each user can only read or modify
  their own rows.
- Your encrypted Twilio Auth Token is additionally protected at the
  column level: even with full database read access, the ciphertext can
  only be decrypted by the server-side Edge Functions that need it for
  webhook signature validation.

## How data is shared

We do not sell, rent, or share your data with any third party. The
App has no third-party analytics SDKs, advertising SDKs, or tracking
pixels.

The single exception is **your own Twilio account**, which you
configure yourself. The App makes calls to Twilio's REST API on your
behalf (to configure webhooks); the data sent to Twilio is the
information that Twilio already has about your account (your SID,
your auth token, your phone number, and our webhook URLs).

## Data retention and deletion

- Configuration data and story content persist until you delete them
  from within the App.
- Account deletion is immediate and cascades to all of your stories,
  settings, and the encrypted Twilio token in a single transaction.
- Audit-log entries persist for forensic purposes after account
  deletion, but the user_id is nulled out (`on delete set null`), so
  no personally identifying information remains.

## Children's privacy

The App is not directed at children under 13 and we do not knowingly
collect personal information from children under 13.

## Your choices

- You can review and edit your configuration data at any time from the
  Settings tab.
- You can change your email or password from Account Settings.
- You can permanently delete your account and all associated data from
  Account Settings.

## Contact

Privacy questions: info@jordanmeller.com

## Changes to this Policy

We may update this Policy from time to time. Material changes will be
announced in-app on next launch.
