---
title: Space Posses Privacy Policy
---

# Space Posses Privacy Policy

_Last updated: 2026-12-04_

Space Posses ("the app") is a turn-based space-western artillery game for Android, published by Aviv Vromen ("I", "me").
This policy explains what the app collects, why, and what you can do about it.

## Summary

- The only personal information you give the app is a **profile name** you make up yourself.
- There are **no accounts, no email sign-in, no ads, no analytics and no tracking**.
- Online match data is stored on my game server only to run your games.
- Nothing is sold or shared for advertising.

## What the app collects

**Local (hotseat) play** sends nothing anywhere. Everything stays on your device.

**Online play** uses my game server. When you create an online profile, the server stores:

| Data | Why |
| --- | --- |
| **Profile name** that you choose (it does not have to be your real name) | It is shown to the other players in your matches. |
| A random **player ID** and a random **access token** | They identify your profile to the server. The server keeps only a one-way hash of the token. |
| **Match data**: the players in each match, every move (aim, power, weapon and so on), turn timers and results | Needed to run the game and replay matches on each player's device. |
| **In-game notices** (for example "it's your turn") | Shown in the app; the server keeps at most the 50 most recent per player. |
| The time your profile was created | Housekeeping. |

The app does **not** collect your real name, email address, phone number, contacts, location, photos, advertising ID or
any other device identifier.

**Turn notifications.** If you allow notifications, the app checks the server in the background from time to time and shows a
notification on your device when it is your turn. No push-notification token is sent to the server.

**Server logs.** Like any web service, the hosting provider (Google Cloud Run) briefly records standard request logs, such as
IP address, time and requested path, for security and troubleshooting. I do not use them to identify or profile anyone.

## Where data is stored

The game server runs on Google Cloud (Cloud Run and Firestore, United States region). Google acts as my infrastructure
provider; see the [Google Cloud Privacy Notice](https://cloud.google.com/terms/cloud-privacy-notice).
All traffic between the app and the server is encrypted with HTTPS.

## Sharing

Your profile name and your moves are visible to the other players in the same match. Apart from the hosting provider
mentioned above, no data is shared with anyone, and it is never sold or used for advertising.

## Retention and deletion

Profiles and match data are kept while the online service runs, so that your match history keeps working.
Your profiles are also stored on your device. Uninstalling the app, or clearing its data, removes them from your device but not from the server.

To have your server data deleted, email **avivvro@gmail.com** with your profile name (step-by-step instructions: [Delete your profile](https://springbot.github.io/space-posses-privacy/delete/)). I will delete your profile and
the data linked to it within 30 days. In matches with other players, your moves may be kept in anonymised form so that
their match history still works.

## Children

The app is not directed at children under 13 and does not knowingly collect personal information from them. If you
believe a child has created a profile with personal information in the name, contact me and I will delete it.

## Changes

If this policy changes, the new version will be posted at this address with a new "Last updated" date.

## Contact

Aviv Vromen: **avivvro@gmail.com**
