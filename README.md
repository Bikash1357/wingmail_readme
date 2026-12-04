<div align="center">

<img src="assets/brand/feature_graphic_1024x500.png" alt="Wingmail — messages that take their time" width="100%" />

# Wingmail

**Letters carried by pigeon, at a bird's pace, over real geography.**

Write a letter, release the bird, and watch it fly the great circle from you to them.
The letter stays sealed the whole way and opens only when the pigeon lands.

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Live-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.expentureltd.wingmail)
&nbsp;
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

</div>

---

## Contents

- [The idea](#the-idea)
- [Screenshots](#screenshots)
- [Features](#features)
- [Engineering highlights](#engineering-highlights)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Testing and quality](#testing-and-quality)
- [About this repository](#about-this-repository)

---

## The idea

Every messaging app competes to be instant. Wingmail goes the other way: **the waiting is the product.**

A letter leaves from where you are and flies to where the other person is, at the real speed of a carrier pigeon.

| Flight rule | Value |
| --- | --- |
| Cruising speed | **60 km/h** |
| Rest stop | **45 min** after every **4 h** in the air |
| Route | Great-circle path between sender and recipient |

A letter across the city lands the same afternoon. One across the country takes a day or two. One across an ocean takes most of a week. You can watch the bird cross the map the whole time.

---

## Screenshots

<div align="center">
<table>
  <tr>
    <td><img src="assets/store/play/one_store.png" width="240" alt="Messages" /></td>
    <td><img src="assets/store/play/two_store.png" width="240" alt="Screenshot 2" /></td>
    <td><img src="assets/store/play/three_store.png" width="240" alt="Screenshot 3" /></td>
  </tr>
  <tr>
    <td><img src="assets/store/play/four_store.png" width="240" alt="Screenshot 4" /></td>
    <td><img src="assets/store/play/five_store.png" width="240" alt="Screenshot 5" /></td>
    <td><img src="assets/store/play/six_store.png" width="240" alt="Screenshot 6" /></td>
  </tr>
</table>
</div>

---

## Features

| | Feature | What it does |
| --- | --- | --- |
| 🗺️ | **Live flight map** | Shows the route, the bird's current position, its rest stops, and the distance left, on an OpenStreetMap map. |
| 🔒 | **Sealed until it lands** | Nobody can read a letter in flight: not the recipient, not an admin, not anyone querying the database. The server enforces this. |
| 🕊️ | **Send a flock** | Write once and send to several people. The birds leave together and are tracked as one dispatch, but each flies its own distance. |
| 📷 | **Memories in the envelope** | Photos travel inside the sealed letter and arrive with it. |
| 🔖 | **Your own mark** | Your handle is drawn as a wax-seal QR code that you can share, save, or scan from someone else's screen. No phone numbers needed. |
| ✉️ | **Accept-first connections** | A stranger's first letter is a request. You can accept it, decline it (the bird flies the letter home), or block the sender. |
| ❤️ | **Reactions and replies** | React to a letter or write back once it has landed. Replies are grouped into conversations. |
| 🎟️ | **Stamps (in-app currency)** | Bought with Google Play Billing. New accounts get 25 free stamps. |
| 💨 | **Tailwinds** | Spend stamps to speed up a bird that is already flying. A boost only applies to the distance left, so boosting early is worth more. |
| 🌾 | **Feed the pigeon** | The recipient can tip the bird that delivered their letter, and the sender is told about it. |
| 🔔 | **Push notifications** | Alerts when a letter is sent to you and when it lands, plus local reminders. |
| 🔄 | **Silent in-app updates** | New versions download in the background through Play's flexible update flow, without interrupting the user. |
| 🎨 | **Period design** | Aged paper, iron-gall ink, and custom fonts (IM Fell English, EB Garamond, Caveat handwriting) with hand-built animations like the letter unfolding and the wax seal. |

---

## Engineering highlights

Wingmail has **no backend application server**. The interesting work is in making a client-only Firebase app secure, correct, and cheap to run.

### 1. Security rules as the backend
About 900 lines of `firestore.rules` define the schema and enforce every guarantee. Some examples:
- **Server-side time lock.** A letter's body is stored in a separate *sealed* document that the rules release only when `request.time >= arrivesAt`. A modified client still can't open a letter early.
- **Closed lists.** Reactions, pigeon-feed tips, and stamp pack sizes are fixed lists checked in the rules. A free-text field on a landed letter can't become a second, unsealed message channel.
- **Sent letters can't change.** `allow update, delete: if false` on letters.

### 2. Flight physics engine
`GeoService` builds the great-circle route between two coordinates and works out the arrival time: cruising speed, a rest stop every 4 hours, and a minimum flight time so that two people in the same building still get a valid, future arrival that the rules accept. All constants live in one place so they can later move to remote config.

### 3. Payments with an append-only ledger
- Google Play Billing for consumable stamp packs. Play sets the prices and shows them in the buyer's local currency.
- **No balance is stored anywhere.** The balance is always a sum over append-only ledger entries, so there's no counter that two writes could corrupt.
- **Replay-proof credits.** Play can deliver the same purchase twice. Each purchase is credited exactly once, and a duplicate delivery counts as success, not as an error.

### 4. Push notifications without Cloud Functions
FCM can't schedule a message for "when the pigeon lands", and Cloud Functions need a paid billing account. Instead, a **Cloudflare Worker on a 5-minute cron**:
- authenticates to Google as a service account (OAuth2 JWT) and calls the Firestore REST API and FCM HTTP v1;
- reads only the **envelope** (sender, recipient, arrival time) and never the letter body;
- checks overlapping time windows, so a late or failed run can't miss a letter;
- is **idempotent**: a separate, client-inaccessible `notifications/{letterId}` marker stops duplicate pushes.

### 5. Bandwidth and memory optimisation
- **Immutable on-disk cache.** A sealed letter never changes after it's sent, so once read it's cached to disk per account and never needs invalidating. Cold starts no longer re-download the whole mailbox. The cache is erased on sign-out.
- **Platform-conditional imports.** The cache's `dart:io` part is replaced with a stub on web, so the same codebase still builds for web.
- **Photos inside the seal.** Images are downscaled when picked and stored as base64 in the sealed document, so they're covered by the same time lock and stay under Firestore's 1 MiB document limit. They're decoded once and kept in memory, which keeps the letter-opening animation smooth.

### 6. Data modelling details
- **Deterministic connection IDs** (the two user IDs sorted and joined). Checking whether two people are connected is a single document read, not a query, and two people writing to each other at the same moment can't create duplicate connections.
- **Collection-group queries** power the admin reporting across every user's ledger.

### 7. The full product, not just the app
| Part | What it is |
| --- | --- |
| `lib/` | The Flutter app, released on Google Play |
| `worker/` | Cloudflare Worker that sends push notifications on a schedule |
| `admin/` | Static, **read-only** admin console (Firebase JS SDK). It shows activity, connections, reports, and stamp sales, and is designed never to fetch what anyone wrote. |
| `website/` | Marketing site in Next.js 15, React 19, and Tailwind CSS v4, statically exported to Firebase Hosting |
| `firestore.rules` | The security model |

---

## Architecture

```mermaid
flowchart LR
    subgraph Client["📱 Flutter app (Android)"]
        UI[Screens & widgets]
        SVC[Services<br/>Letter · Geo · Wallet · Billing]
        CACHE[(Sealed cache<br/>on disk)]
        UI --> SVC --> CACHE
    end

    subgraph Firebase["🔥 Firebase"]
        AUTH[Auth<br/>Google Sign-In]
        FS[(Firestore)]
        RULES{{Security rules<br/>time lock · ledger · closed lists}}
        FCM[Cloud Messaging]
        RULES --- FS
    end

    PLAY[Google Play<br/>Billing & In-app Update]
    OSM[OpenStreetMap<br/>tiles & Nominatim]
    WORKER[☁️ Cloudflare Worker<br/>cron every 5 min]
    ADMIN[🛠️ Admin console<br/>read-only]
    WEB[🌐 Next.js website]

    SVC --> AUTH
    SVC --> RULES
    SVC --> PLAY
    SVC --> OSM
    WORKER -- reads envelopes only --> FS
    WORKER --> FCM --> Client
    ADMIN -- read-only --> RULES
    WEB -- visit counter --> FS
```

---

## Tech stack

| Layer | Technologies |
| --- | --- |
| **App** | Flutter, Dart 3 |
| **Auth** | Firebase Authentication, Google Sign-In |
| **Database** | Cloud Firestore and security rules |
| **Maps & location** | `flutter_map`, `latlong2`, `geolocator`, OpenStreetMap Nominatim |
| **Payments** | Google Play Billing (`in_app_purchase`) |
| **Notifications** | Firebase Cloud Messaging, `flutter_local_notifications` |
| **Sharing** | `qr_flutter`, `mobile_scanner`, `share_plus`, `app_links` (deep links) |
| **Updates** | Play In-App Updates (`in_app_update`) |
| **Serverless jobs** | Cloudflare Workers (cron), Firestore REST, FCM HTTP v1 |
| **Web** | Next.js 15, React 19, TypeScript, Tailwind CSS v4, Firebase Hosting |
| **Admin** | Vanilla JS, Firebase JS SDK |

---

## Project structure

```text
lib/
├── main.dart            # App entry: Firebase, billing, notifications, updates
├── models/              # Journey, Dispatch, LedgerEntry, StampPack, Boost, Memory, Reaction…
├── services/            # Business logic and data access
│   ├── letter_service.dart      # Send, seal, open, reply
│   ├── geo_service.dart         # Great-circle routes & flight timing
│   ├── wallet_service.dart      # Append-only stamp ledger
│   ├── billing_service.dart     # Google Play Billing
│   ├── connection_service.dart  # Accept-first social graph
│   ├── sealed_cache*.dart       # Platform-conditional disk cache
│   ├── push_service.dart        # FCM registration
│   └── update_service.dart      # Play in-app updates
├── screens/             # Home, Send, Messages, Journey, Stamps, Profile, Onboarding…
├── widgets/             # Unfolding letter, wax button, journey map, pigeon animations…
└── theme/               # Period design system
worker/                  # Cloudflare Worker — scheduled push notifications
admin/                   # Read-only admin console
website/                 # Next.js marketing site
firestore.rules          # Security model
test/                    # Unit tests
```

About **23,000 lines of Dart** across the app, plus the worker, admin console, and website.

---

## Testing and quality

- Unit tests for the money and data paths that are easiest to get wrong: the **stamp ledger** (crediting, spending, replay protection), **tailwind boost** timing, and **memory** encoding.
- `flutter analyze` with `flutter_lints`, with zero warnings.
- Defensive platform guards around billing, scanning, and updates, so the app still builds and runs on web and desktop.

```bash
flutter pub get
flutter analyze
flutter test
```

---

## About this repository

Wingmail is a **released product on Google Play**. The source code is kept private. This README describes what the app does and how it's built.

**Code walkthroughs are available on request** for interviews.

<div align="center">

**Built by [Bikash1357](https://github.com/Bikash1357)**

[Google Play](https://play.google.com/store/apps/details?id=com.expentureltd.wingmail)

</div>
