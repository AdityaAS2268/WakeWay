# WakeWay – Phase 1: Requirements and System Design

**Project:** WakeWay – Never miss your destination again.
**Status:** Draft for review – D-01, D-02, D-05 and D-12 approved; decisions marked *Proposed* still need approval before Phase 2
**Inputs:** [BLUEPRINT.md](BLUEPRINT.md) and the project guide

This single document covers all of Phase 1:

| Part | Topic |
|---|---|
| 1A | Requirements analysis (SRS) |
| 1B | System architecture |
| 1C | Multi-user and tenant design |
| 1D | Database design |
| 1E | API contract |
| 1F | Development environment plan |
| – | Decision log and deliverables checklist |

---

# Part 1A – Requirements Analysis


### 1. Purpose and scope

WakeWay is an Android-first mobile app that raises an alarm when a traveller enters a chosen radius around their destination. It is a **destination proximity alert**: it uses straight-line (Haversine) distance, not distance along a road or railway, and it does not predict arrival time.

The core product is the **on-device tracking and alert engine**. Accounts, history, maps and the backend support it but must never stop an already-started journey from tracking and alerting.

### 2. Users and usage context

| Persona | Situation | What they need most |
|---|---|---|
| Overnight bus passenger | Sleeps for hours, phone locked in a pocket, weak or no mobile data on highways | Alarm that wakes them reliably, works offline, doesn't drain the battery overnight |
| Daily train commuter | Same route every day, may doze off or be absorbed in their phone | Saved destinations, quick start, alarm that is hard to miss |
| Traveller in an unfamiliar city | Doesn't know the stops or local language | Easy destination search, clear map, confidence the alert will fire |

Typical conditions: phone locked or app in the background, intermittent connectivity, moving at 20–120 km/h, poor GPS near stations, tunnels and dense buildings.

### 3. Definitions

| Term | Meaning |
|---|---|
| Destination | A named place with latitude and longitude |
| Alert radius | Distance in metres from the destination at which the alarm should fire |
| Journey | One trip from start until it is completed or cancelled |
| Location fix | One location reading from the device: latitude, longitude, accuracy, timestamp |
| Reliable fix | A fix that passes the validation rules in FR-TRK-03 |
| Entry | The point where reliable fixes show the device is inside the alert radius |

Priority uses **MoSCoW**: **Must** (MVP cannot ship without it), **Should** (MVP, can slip if needed), **Could** (nice to have), **Won't (MVP)** (explicitly out of scope for now).

---

### 4. Functional requirements

#### 4.1 Accounts and authentication (FR-AUTH)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-AUTH-01 | A user can register with name, email and password. | Must | Duplicate email is rejected with a clear message. Password rules are enforced. Password is never stored in plain text. |
| FR-AUTH-02 | A registered user can log in with email and password. | Must | Wrong credentials give a generic error that doesn't reveal whether the email exists. |
| FR-AUTH-03 | The app keeps the user signed in between launches until they log out or the session expires. | Must | Reopening the app does not ask for login while the refresh credential is valid. Credentials are kept in secure device storage. |
| FR-AUTH-04 | A user can log out. | Must | Tokens are removed from the device. The next user on the same device cannot see the previous user's data (see FR-DATA-02). |
| FR-AUTH-05 | A user can view and edit their profile (name). | Should | Changes sync to the backend when online. |
| FR-AUTH-06 | A user can delete their account and server-side data. | Should | After deletion the account can't log in and its records are removed or anonymised. Exact behaviour decided in 1C/1D. |

#### 4.2 Destinations (FR-DEST)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-DEST-01 | A user can search for a destination by name. | Must | Typing "Salem Junction" returns matching places with name, address detail and coordinates. Search waits for the user to pause typing (no request per keystroke), respecting the geocoding service's rate limits. |
| FR-DEST-02 | A user can select a destination from search results. | Must | The selected name, latitude and longitude are stored with the journey configuration. |
| FR-DEST-03 | A user can choose a destination by tapping or long-pressing on the map. | Should | Coordinates come from the tapped point; a readable name is looked up when online, otherwise a coordinate label is used. |
| FR-DEST-04 | A user can save a destination and see their saved list. | Must | Saved destinations belong only to that user and are available offline once loaded. |
| FR-DEST-05 | A user can delete a saved destination. | Must | Deleting it does not change past journeys, which keep their own copy of the name and coordinates. |
| FR-DEST-06 | Recently used destinations are shown for quick reuse. | Should | Works offline from the local cache. |
| FR-DEST-07 | When search is unavailable (offline or service error), the app says so clearly and still offers saved and recent destinations. | Must | No crash or endless spinner; user can still start a journey from a saved/recent destination. |

#### 4.3 Journey configuration and control (FR-JRN)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-JRN-01 | A user can set the alert radius for a journey. | Must | Preset options (initially 500 m, 1 km, 2 km) plus a custom value within allowed limits (see OQ-03). The radius is shown as a circle on the map. |
| FR-JRN-02 | Before starting, the app validates the destination and radius. | Must | Invalid coordinates or out-of-range radius block the start with a clear message. |
| FR-JRN-03 | Before starting, the app checks location services and required permissions and guides the user to fix anything missing. | Must | If permission is denied, tracking does not start and the app explains why it is needed (see FR-PERM). |
| FR-JRN-04 | If the user is already inside the radius at start, the app warns them. | Should | Warning offered before tracking starts; user can still choose a smaller radius or cancel. |
| FR-JRN-05 | Starting a journey gives it a stable unique ID and saves it on the device before tracking begins. | Must | Journey survives app restart. The same ID is later used for backend sync so retries do not create duplicates. |
| FR-JRN-06 | Only one journey can be active at a time per device. | Must | Trying to start a second one asks the user to cancel the current one first. |
| FR-JRN-07 | The user can see the active journey: destination, current straight-line distance, radius, and tracking status. | Must | Values update as new reliable fixes arrive; the screen states that distance is straight-line. |
| FR-JRN-08 | The user can cancel an active journey at any time. | Must | Tracking stops, the ongoing notification is removed, journey is recorded as CANCELLED. |
| FR-JRN-09 | After the alarm, the user can finish the journey. | Must | Journey is recorded as COMPLETED and tracking stops. |
| FR-JRN-10 | Journey state changes follow a defined state machine (CREATED → ACTIVE → ALERT_TRIGGERED → COMPLETED, plus CANCELLED). | Must | Invalid transitions are rejected by the journey logic, not just hidden in the UI. Full transition table is a 1B deliverable. |
| FR-JRN-11 | Starting, tracking and alerting do not require internet once the destination coordinates are known. | Must | With mobile data and Wi-Fi off, a journey to a saved destination can start, track and alert. |

#### 4.4 Location tracking (FR-TRK)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-TRK-01 | While a journey is active, the app receives periodic location fixes from the device. | Must | Initial test values: about every 5–10 s and/or 20–50 m of movement. Final values are set from real-device testing (NFR-BAT). |
| FR-TRK-02 | Tracking continues with the app minimised or the screen locked, using an Android foreground service with a visible ongoing notification. | Must | Verified on physical devices for at least the duration in NFR-REL-02. Limits are described honestly (section 7). |
| FR-TRK-03 | Each fix is validated before use: coordinates in valid range, accuracy within an acceptable limit, timestamp recent, not a duplicate, journey still active. | Must | Fixes failing any rule are ignored for alerting. Thresholds are explicit, documented and unit-tested (decided in Phase 5). |
| FR-TRK-04 | Distance to the destination is computed on the device as straight-line (Haversine) distance in metres. | Must | Matches reference values within a documented tolerance in unit tests. No location is sent to the server for this. |
| FR-TRK-05 | The app detects and tells the user when location is turned off, permission is revoked, or no reliable fix has arrived for too long. | Must | The tracking notification and screen show a warning. The app does not pretend to be tracking. |
| FR-TRK-06 | Tracking stops automatically when the journey is completed or cancelled. | Must | No location requests continue after the journey ends. |
| FR-TRK-07 | If the app process is killed while a journey is active, the journey is restored from local storage when the app or service is restarted. | Must | Active journey and its configuration are recovered without needing the server. |
| FR-TRK-08 | After a phone restart, the app attempts to restore an active journey. | Should | Behaviour depends on Android version and permissions; if automatic restart isn't allowed, the user is prompted to resume. Verified in Phase 6. |
| FR-TRK-09 | A mock location source can replace the real one for development and testing. | Must | Distance, validation and alert logic can be tested with scripted fix sequences without travelling. |

#### 4.5 Alert and alarm (FR-ALR)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-ALR-01 | The alarm fires when reliable fixes show the device has entered the alert radius. | Must | A scripted approach sequence triggers exactly one alert. |
| FR-ALR-02 | A single poor-accuracy or stale fix inside the radius does not trigger the alarm on its own. | Must | Test: one noisy fix inside the radius, others outside → no alarm. Exact rule (e.g. consecutive fixes, accuracy-adjusted distance) decided and tested in Phase 5. |
| FR-ALR-03 | The alarm fires only once per journey; GPS jitter around the boundary does not re-trigger it. | Must | Test: fixes oscillating 950/1050/980/1020 m around a 1000 m radius → one alert. |
| FR-ALR-04 | The alarm plays sound and vibrates, and shows a high-priority notification. | Must | Works with the screen locked. Sound and vibration can be configured in preferences (FR-PREF). |
| FR-ALR-05 | Where the platform allows, the alarm shows a full-screen alarm screen over the lock screen. | Should | Depends on Android version, permissions and Play policy; must be tested, not assumed. |
| FR-ALR-06 | The user can stop the alarm from the notification and from the alarm screen. | Must | Stopping the alarm silences sound and vibration and leads to finishing the journey. |
| FR-ALR-07 | If the user does not respond, the alarm keeps alerting for a set time or repeats. | Should | Duration/repeat policy to decide (OQ-05). The alarm must not stop silently after one short sound. |
| FR-ALR-08 | The alarm should still sound when the phone is in silent or Do Not Disturb mode, if the platform permits for alarm-type sounds. | Should | Behaviour verified per Android version; limits documented. |

#### 4.6 Journey history (FR-HIST)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-HIST-01 | A user can view a list of their past journeys. | Must | Shows destination, date/time, radius and outcome (completed or cancelled). Only the signed-in user's journeys appear. |
| FR-HIST-02 | A user can open a journey's details. | Should | Shows start/end time, destination snapshot and status. |
| FR-HIST-03 | Journeys finished offline appear in history and sync to the server later. | Must | See FR-SYNC. |
| FR-HIST-04 | History does not store the user's full location trail by default. | Must | Only journey metadata is stored and synced, not every fix (privacy by design). |

#### 4.7 Preferences (FR-PREF)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-PREF-01 | A user can set a default alert radius. | Must | Pre-filled when configuring a new journey. |
| FR-PREF-02 | A user can choose the alarm sound. | Should | From a small built-in set; preview before saving. |
| FR-PREF-03 | A user can turn vibration on or off. | Must | Applied to the next alarm. |
| FR-PREF-04 | Preferences needed during a journey are available offline. | Must | Stored locally; synced to the server when online. |

#### 4.8 Synchronisation (FR-SYNC)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-SYNC-01 | Changes made offline (journeys, saved destinations, preferences) are queued locally and sent when connectivity returns. | Must | Turning data off, completing a journey and turning data on results in the journey appearing on the server. |
| FR-SYNC-02 | Retrying a sync never creates duplicate server records. | Must | Uses stable client-generated IDs and idempotent operations (designed in 1E). |
| FR-SYNC-03 | Sync handles expired login by refreshing credentials, and keeps queued items if refresh fails. | Must | No queued data is lost because of an expired token. |
| FR-SYNC-04 | Sync never interrupts or slows an active journey's tracking. | Must | Sync failures do not affect the alarm. |
| FR-SYNC-05 | Conflicts (same record changed on two devices) are resolved by a defined rule. | Should | Rule chosen in 1E (OQ-07). |

#### 4.9 Permissions and onboarding (FR-PERM)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-PERM-01 | Before asking for location permission, the app explains in plain language why it is needed and that location stays on the phone. | Must | Explanation screen shown before the system dialog. |
| FR-PERM-02 | The app requests notification permission where the Android version requires it, and explains why. | Must | Without it, the user is warned that the alarm notification may not show. |
| FR-PERM-03 | The app requests only the location permissions actually needed for the chosen tracking design. | Must | Whether "background location" (all-the-time) permission is needed, or a foreground service started from the app is enough, is verified against current Android rules in Phase 6. |
| FR-PERM-04 | If battery optimisation is likely to kill tracking, the app guides the user to exempt WakeWay. | Should | Guidance shown, not forced; OEM-specific notes documented. |
| FR-PERM-05 | If the user refuses a required permission, the app explains the consequence and how to enable it later. | Must | No repeated nagging; link to system settings. |

#### 4.10 Data protection (FR-DATA)

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-DATA-01 | The backend only returns and changes records belonging to the authenticated user (tenant-scoped). | Must | Test: user B requesting user A's journey or destination gets "not found" or "forbidden". |
| FR-DATA-02 | On logout, the local data of that user is cleared or made inaccessible to the next user. | Must | An active journey must be cancelled or ended before logout, or the user is warned. |
| FR-DATA-03 | The app clearly shows when tracking is active. | Must | Ongoing notification is visible for the whole active journey. |

---

### 5. Non-functional requirements

Numbers marked *initial target* are starting points to be measured and adjusted in Phase 10, not promises.

| ID | Category | Requirement |
|---|---|---|
| NFR-REL-01 | Reliability | In scripted tests with mock locations, the alert fires exactly once on entry for 100% of the defined scenarios, and never for the defined noise-only scenarios. |
| NFR-REL-02 | Reliability | On test devices with permissions granted and battery optimisation exempted, tracking continues with the screen locked for at least 4 hours (*initial target*). |
| NFR-REL-03 | Reliability | Once entry is detected from reliable fixes, the alarm starts within 5 seconds (*initial target*). |
| NFR-REL-04 | Reliability | No crash or data loss when connectivity, location services or permissions change mid-journey. |
| NFR-OFF-01 | Offline | All of journey start (from saved/recent destination), tracking, alert and journey completion work with no network. |
| NFR-BAT-01 | Battery | A 2-hour journey uses no more than about 10–15% battery on a mid-range test device (*initial target*, to be measured). |
| NFR-BAT-02 | Battery | No location requests, wake locks or services remain active after a journey ends. |
| NFR-PERF-01 | Performance | App is usable within 3 seconds of a cold start on a mid-range device (*initial target*). |
| NFR-PERF-02 | Performance | Destination search shows results within 3 seconds on a normal mobile connection, excluding service outages. |
| NFR-SEC-01 | Security | All backend traffic uses HTTPS outside local development. |
| NFR-SEC-02 | Security | Passwords are hashed with a modern password-hashing algorithm; tokens are stored in secure device storage. |
| NFR-SEC-03 | Security | Every protected endpoint checks the authenticated user; user ID is never taken from the request body for authorization. |
| NFR-SEC-04 | Security | No passwords, tokens or unnecessary location data appear in logs. No secrets are committed to Git. |
| NFR-PRIV-01 | Privacy | Continuous location fixes never leave the device in the MVP. |
| NFR-PRIV-02 | Privacy | A privacy explanation lists what is stored on the phone and on the server. |
| NFR-MAINT-01 | Maintainability | Distance calculation, fix validation, alert evaluation and journey state logic are pure, isolated modules with unit tests. |
| NFR-MAINT-02 | Maintainability | Changing the location library or adding a notification channel doesn't require changing alert logic (low coupling). |
| NFR-COMP-01 | Compatibility | Supports a defined Android version range (OQ-01) and is tested on at least two physical devices from different manufacturers. |
| NFR-USE-01 | Usability | Main flow (open app → pick saved destination → start) takes 3 taps or fewer. |
| NFR-USE-02 | Usability | The alarm is noticeable to a sleeping user: loud by default, with vibration, and clear stop control. |
| NFR-LEGAL-01 | Compliance | Map and geocoding usage follows the provider's usage policy, including OpenStreetMap attribution, caching and rate limits. |

---

### 6. MVP boundaries

**In the MVP**
- Accounts: register, login, logout, profile, tenant-ready data model.
- Destinations: search, map selection, saved and recent destinations.
- Journeys: radius setup, start, cancel, finish, one active journey.
- On-device tracking in foreground and background, with validation.
- Proximity alarm: sound, vibration, notification, stop control.
- History, preferences, offline operation and sync.

**Not in the MVP**
- Route-aware (road/rail distance) alerts and arrival-time prediction.
- Smartwatch, Android Auto, wearables.
- Shared or live journeys, emergency contacts.
- Offline map downloads (the map may be unavailable offline; tracking still works).
- Organisation/family administration.
- iOS release (code stays cross-platform where practical, but only Android is built and tested).
- Uploading location trails.

---

### 7. Platform and reliability constraints

These are facts the app has to live with. The UI and documentation must not promise more.

1. **Phone off = no tracking.** A powered-off phone cannot run WakeWay.
2. **Android can still stop tracking.** A foreground service makes background work much more reliable but not guaranteed: force-stop, revoked permissions, aggressive manufacturer battery managers and very low battery can stop it.
3. **Permissions change across Android versions.** Notification permission, background location, foreground service types and full-screen alarm rules differ by Android version and by Play Store policy. Each must be checked against current documentation in Phase 6/7.
4. **Restart recovery is limited.** Starting location tracking from the background after a reboot is restricted on recent Android versions. The fallback is prompting the user to resume.
5. **GPS is noisy.** Readings jump, especially near stations, in tunnels and between tall buildings. Alerting must rely on validated fixes, not single readings.
6. **Straight-line distance.** A station can be 800 m away geographically while the train is still several kilometres away by track. The radius should be chosen with this in mind, and the app should say so.
7. **Public OSM services are limited.** Public map tiles and Nominatim have usage limits; heavy use needs another provider or self-hosting before production.

---

### 8. Key use cases

#### UC-01 Start a journey and get woken up (main flow)

1. User opens WakeWay (already signed in).
2. User searches "Salem Junction" or picks it from saved destinations.
3. User chooses 1 km radius and taps Start.
4. App checks permissions and location services, saves the journey locally, starts the foreground service and shows "Tracking to Salem Junction".
5. User locks the phone and sleeps. Mobile data drops out on the way.
6. Reliable fixes show the phone has entered the 1 km radius.
7. Alarm sounds and vibrates; notification and (where allowed) a full-screen alarm appear.
8. User stops the alarm and finishes the journey.
9. Journey is marked COMPLETED locally and synced when data returns.

**Alternate flows**
- 2a. Offline: search unavailable → user picks a saved/recent destination (FR-DEST-07).
- 4a. Permission denied → explanation, tracking not started (FR-PERM-05).
- 4b. Already inside radius → warning (FR-JRN-04).
- 5a. Location turned off mid-journey → warning notification (FR-TRK-05).
- 5b. App killed by system → journey restored from local storage (FR-TRK-07).
- 6a. Noisy fix inside radius → ignored until confirmed (FR-ALR-02).
- 7a. User doesn't respond → alarm continues/repeats (FR-ALR-07).
- Any step: user cancels → CANCELLED, tracking stops (FR-JRN-08).

#### UC-02 Manage saved destinations
Search or tap the map → save with a name → appears in saved list (offline too) → delete when no longer needed.

#### UC-03 Review history
Open History → see own past journeys with outcome → open details.

#### UC-04 Change preferences
Set default radius, alarm sound and vibration → used by the next journey, offline too.

---

### 9. Open questions

These need your decision. Suggested defaults are proposals, not agreed requirements.

| ID | Question | Suggested default |
|---|---|---|
| OQ-01 | Which Android versions must be supported (minimum version)? | Android 10 (API 29) and up, to be checked against the React Native version chosen in 1F |
| OQ-02 | Must the user be logged in to start a journey, or can they use WakeWay without an account (guest mode)? | Allow starting a journey without login; account needed only for sync, saved destinations across devices and history backup. Fits the "core engine never depends on backend" principle. |
| OQ-03 | What are the minimum and maximum alert radius values? | 200 m to 10 km, default 1 km |
| OQ-04 | Should a journey auto-expire if it's been active too long (e.g. user forgot to cancel)? | Warn after 12 hours, auto-cancel after 24 hours |
| OQ-05 | How long should the alarm ring without response, and should it repeat? | Ring for 1 minute, repeat every 2 minutes up to 5 times |
| OQ-06 | What app languages are needed for the MVP? | English only, with text kept in resource files so Tamil or others can be added later |
| OQ-07 | How should sync conflicts be resolved? | Last-write-wins by server timestamp for preferences and destinations; journeys are created once and only change status forward |
| OQ-08 | Should there be a snooze option on the alarm? | No snooze in MVP, since snoozing could make the user miss the stop |
| OQ-09 | Should the user be able to choose units (km/miles)? | Metric only for MVP |
| OQ-10 | Is the MVP aimed at a Play Store release or a college demo/APK? | Affects how strictly Play policy (e.g. background location, full-screen alarms) shapes the design |

---

### 10. Traceability to later phases

| Requirement group | Designed in | Built in | Tested in |
|---|---|---|---|
| FR-AUTH, FR-DATA | 1C, 1D, 1E | Phase 3 (UI), Phase 8 (backend) | Phase 10 |
| FR-DEST | 1B, 1D, 1E | Phase 4 | Phase 10 |
| FR-JRN | 1B (state machine), 1D | Phases 3, 5 | Phases 5, 10 |
| FR-TRK | 1B | Phases 5, 6 | Phases 5, 6, 10 |
| FR-ALR | 1B | Phases 5, 7 | Phases 5, 7, 10 |
| FR-HIST, FR-PREF | 1D, 1E | Phases 3, 8 | Phase 10 |
| FR-SYNC | 1B, 1E | Phase 9 | Phases 9, 10 |
| FR-PERM | 1B | Phases 5, 6, 7 | Phases 6, 10 |
| NFRs | 1B | All | Phase 10 |

---

# Part 1B – System Architecture

## 1B.1 Architecture at a glance

WakeWay is three cooperating parts. Only the first is needed for a journey to work.

| Part | Runs on | Responsible for | Needed during a journey? |
|---|---|---|---|
| **On-device journey core** | Phone (TypeScript, plus Kotlin for the foreground service) | Location fixes, validation, distance, alert decision, journey state, alarm | **Yes – the product** |
| **App shell** | Phone (React Native UI) | Screens, navigation, search, map, settings, history views | Only to start/stop and view |
| **Account backend** | Server (FastAPI + PostgreSQL) | Accounts, saved destinations, journey history, preferences, sync | **No** |

```text
┌──────────────────────────── PHONE ─────────────────────────────┐
│                                                                │
│  APP SHELL (React Native UI)                                   │
│  Screens ─ Navigation ─ Map ─ Search ─ History ─ Settings      │
│        │ commands (start/cancel/finish)    ▲ state updates     │
│        ▼                                   │                   │
│  JOURNEY CORE                                                  │
│  JourneyService ──► JourneyStateManager (state machine)        │
│        │                     ▲                                 │
│        ▼                     │ ALERT event                     │
│  TrackingEngine ──► FixValidator ──► DistanceCalculator        │
│        ▲                     └────► AlertEvaluator ─┐          │
│        │ fixes                                      ▼          │
│  LocationProvider (real | mock)          NotificationEngine    │
│        ▲                                  sound/vibrate/notify │
│        │                                                       │
│  ANDROID: Fused location ─ Foreground Service ─ Notifications  │
│                                                                │
│  LOCAL DATA: SQLite (journeys, cache, prefs, sync queue)       │
│              Secure storage (tokens)                           │
│        │                                                       │
│  SyncService ─► ApiClient ─────────── HTTPS ──────────┐        │
└───────────────────────────────────────────────────────┼────────┘
                                                        ▼
                          FASTAPI BACKEND (modular monolith)
                 auth · users · tenants · destinations · journeys
                 preferences · sync
                                                        │
                                                   POSTGRESQL
External services (phone only): map tiles provider, Nominatim geocoding.
```

## 1B.2 Mobile modules and their contracts

Each module has one job and talks to others only through the interfaces below. These are design contracts in TypeScript; they will be implemented in Phases 3–9.

```typescript
// shared/types/geo.ts
export interface Coordinates { latitude: number; longitude: number; }

export interface LocationFix extends Coordinates {
  accuracyM: number;        // horizontal accuracy radius, metres
  timestampMs: number;      // when the fix was measured (device clock)
  speedMps?: number;
  bearingDeg?: number;
}

// features/tracking/providers/LocationProvider.ts
export interface LocationProvider {
  start(options: TrackingOptions, onFix: (f: LocationFix) => void,
        onError: (e: LocationError) => void): void;
  stop(): void;
}
export interface TrackingOptions { intervalMs: number; minDistanceM: number; highAccuracy: boolean; }
export type LocationError = 'PERMISSION_DENIED' | 'LOCATION_DISABLED' | 'TIMEOUT' | 'UNAVAILABLE';

// features/tracking/engines/DistanceCalculator.ts  (pure)
export function distanceMeters(a: Coordinates, b: Coordinates): number;

// features/tracking/engines/FixValidator.ts  (pure)
export type FixVerdict = { ok: true } | { ok: false; reason: 'OUT_OF_RANGE' | 'LOW_ACCURACY' | 'STALE' | 'DUPLICATE' };
export function validateFix(fix: LocationFix, nowMs: number, previous?: LocationFix,
                            policy?: FixPolicy): FixVerdict;

// features/tracking/engines/AlertEvaluator.ts  (pure)
export interface AlertState { consecutiveInside: number; triggered: boolean; }
export interface AlertDecision { state: AlertState; event?: DestinationApproachingEvent; }
export function evaluate(state: AlertState, fix: LocationFix, distanceM: number,
                         radiusM: number, journey: { id: string; destinationName: string },
                         policy?: AlertPolicy): AlertDecision;

export interface DestinationApproachingEvent {
  type: 'DESTINATION_APPROACHING'; journeyId: string; destinationName: string;
  distanceM: number; at: number;
}

// features/journey/services/JourneyStateManager.ts  (pure)
export type JourneyStatus = 'CREATED' | 'ACTIVE' | 'ALERT_TRIGGERED' | 'COMPLETED' | 'CANCELLED';
export type JourneyCommand = 'START' | 'ALERT' | 'FINISH' | 'CANCEL' | 'EXPIRE';
export function transition(status: JourneyStatus, cmd: JourneyCommand): JourneyStatus; // throws on invalid

// features/notifications/services/NotificationEngine.ts
export interface NotificationEngine {
  showTracking(info: { destinationName: string; distanceM?: number; warning?: string }): void;
  raiseAlarm(e: DestinationApproachingEvent, prefs: AlarmPrefs): void;
  stopAlarm(): void;
  clearTracking(): void;
}
```

**Dependency rule:** arrows only point inward to the pure engines. `DistanceCalculator`, `FixValidator`, `AlertEvaluator` and `JourneyStateManager` import nothing from React Native, storage, network or UI. That makes them unit-testable with plain Jest and portable (see decision D-04).

| Module | Owns | Must not |
|---|---|---|
| Screens/components | Layout, input, showing state | Call GPS, compute distance, change journey state directly |
| JourneyService | Start/cancel/finish use-cases, persistence of the active journey, wiring engines together | Draw UI |
| TrackingEngine | Receiving fixes, calling validator → distance → evaluator, watchdog for missing fixes | Play sounds, talk to the backend |
| LocationProvider | Talking to Android location APIs (or a mock script) | Decide anything about alerts |
| NotificationEngine | Notification channels, sound, vibration, full-screen alarm | Know how journeys are stored |
| Storage (repositories) | Reading/writing SQLite rows | Contain business rules |
| SyncService / ApiClient | Queue upload, retries, token refresh, HTTP | Block or slow the tracking loop |

## 1B.3 Journey state machine

| From \ Command | START | ALERT | FINISH | CANCEL | EXPIRE |
|---|---|---|---|---|---|
| **CREATED** | ACTIVE | ✗ | ✗ | CANCELLED | ✗ |
| **ACTIVE** | ✗ | ALERT_TRIGGERED | ✗ | CANCELLED | CANCELLED (reason EXPIRED) |
| **ALERT_TRIGGERED** | ✗ | ✗ (ignored, already alerted) | COMPLETED | ✗ | COMPLETED (reason AUTO) |
| **COMPLETED** | terminal | | | | |
| **CANCELLED** | terminal | | | | |

- ✗ = rejected by `transition()` and logged; the UI never sets a status directly.
- A user who arrives without the alarm firing ends the journey with CANCEL (reason `USER_ENDED`), so COMPLETED always means "the alarm fired".
- `cancel_reason` values: `USER_CANCELLED`, `USER_ENDED`, `EXPIRED`, `PERMISSION_LOST`.
- Recovery: on app/service restart, a journey stored as ACTIVE resumes tracking; ALERT_TRIGGERED re-shows the alarm notification (not the sound) so the user can finish it.

## 1B.4 Alert policy (initial, to be tuned in Phase 5)

GPS noise is the main threat to reliability, so the rule is explicit and testable.

**Fix acceptance (FixValidator)**

| Rule | Initial value | Why |
|---|---|---|
| Latitude −90…90, longitude −180…180, not (0,0) | fixed | (0,0) is a common "no fix" placeholder |
| Accuracy ≤ `maxAccuracyM` | 100 m | Rejects coarse cell/Wi-Fi fixes that could put the user kilometres off |
| Age ≤ `maxFixAgeMs` | 30 s | Stops old cached fixes from triggering |
| Not identical to the previous fix (same time and coordinates) | fixed | Some providers repeat the last fix |

**Entry decision (AlertEvaluator)** – trigger when either:
1. **Confident single fix:** `distance + accuracy ≤ radius` (the whole uncertainty circle is inside), or
2. **Confirmed entry:** 2 consecutive accepted fixes with `distance ≤ radius`.

Once triggered, the evaluator latches (`triggered = true`) and never emits again for that journey. A fix outside the radius resets `consecutiveInside` to 0.

**Watchdog:** no accepted fix for 120 s while ACTIVE → tracking notification shows "Weak GPS signal" (FR-TRK-05). It never triggers the alarm.

**Worked example** (radius 1000 m): fixes at 1180 m (±20), 1040 m (±25), 960 m (±60), 1010 m (±30), 940 m (±15) → fix 3 is inside but `960 + 60 > 1000` and it is the first inside fix, so no alarm; fix 4 is outside so the counter resets; fix 5 satisfies `940 + 15 ≤ 1000` → alarm once.

**Trade-off:** confirmation adds up to one update interval of delay (≈5–10 s, ≈150–300 m at 100 km/h). This is why the minimum radius is 200 m (D-03) and why the UI suggests ≥1 km for fast trains.

## 1B.5 Where the tracking code runs in the background (key risk)

When the screen is locked, the journey core must keep running. Options:

| Option | How | Pros | Cons |
|---|---|---|---|
| A. JS engine kept alive | Kotlin foreground service holds the process; location callbacks are delivered to the TypeScript engine | One implementation of the logic; simplest to learn | If Android kills and restarts the process, JS may not be running until the app is opened; JS timers can be throttled |
| B. Native engine in the service | Kotlin service gets fused location and runs validation/distance/alert natively; JS only shows state | Most robust; works after process restart without UI | Logic written twice (TS for UI preview/tests, Kotlin for runtime) |
| C. Third-party background-geolocation library | Library manages service and delivery | Fast start | Licensing/maintenance/compatibility risk; less learning; "no speculative dependencies" rule |

**Recommendation (D-04):** start with **A** in Phase 5–6 because it is simplest and keeps one source of truth, but keep the four engines pure and small and describe their behaviour in a shared **test-vector file** (`docs/test-vectors/alert-policy.json`). If Phase 6 device tests show missed alerts after process death, port the engines to Kotlin (**B**) and validate them against the same vectors. Decide after real-device evidence, not before.

## 1B.6 Data flows

**Start journey (online or offline)**
1. UI → `JourneyService.start(destination, radius)`.
2. Validate inputs (FR-JRN-02) → check permissions/location (FR-JRN-03).
3. Generate journey UUID on device → write journey row (status ACTIVE) to SQLite → enqueue `journey.upsert` in sync queue.
4. Start foreground service + LocationProvider → show tracking notification.
5. SyncService uploads when online (never awaited by step 4).

**Each fix**
LocationProvider → TrackingEngine → FixValidator → (if ok) DistanceCalculator → AlertEvaluator → if event: JourneyStateManager `ALERT` → persist status → NotificationEngine.raiseAlarm → enqueue status sync. UI subscribes to journey state for display. Fixes are **not** stored or uploaded (FR-HIST-04).

**Finish/cancel**
UI or notification action → JourneyService → state transition → persist → stop provider/service → clear notification → enqueue sync.

## 1B.7 Authentication flow

1. Register/login → server returns short-lived **access token** (JWT, ~15 min) and long-lived **refresh token** (opaque, ~30 days, rotated on every use).
2. Tokens stored in Android Keystore-backed secure storage, never in SQLite or logs.
3. ApiClient adds `Authorization: Bearer <access>`; on 401 it calls `/auth/refresh` once, retries, and on failure marks the session expired (queued sync items are kept).
4. Logout → `/auth/logout` revokes the refresh token; local user data is cleared (FR-DATA-02).
5. **Guest mode (D-02):** with no account, everything works locally; sync and server history are off. On sign-up, the user can choose to upload saved destinations and preferences.

## 1B.8 Offline and sync design

- **Local first:** every user action writes to SQLite first, then adds a row to `sync_queue`.
- **Client-generated UUIDs** for journeys and saved destinations; the server uses them as primary keys, so re-sending the same create is harmless (idempotent).
- **Queue processing:** FIFO per entity; exponential back-off (e.g. 5 s, 30 s, 2 min, 10 min, then every 30 min); triggered on connectivity change, app foreground and after enqueue.
- **Conflict rule (D-07):** journeys only move forward along the state machine (server rejects backwards moves); destinations and preferences use last-write-wins on `updated_at`.
- **Sync runs outside the tracking path** and can be paused during an alarm.

## 1B.9 Error handling principles

| Situation | Behaviour |
|---|---|
| Location permission revoked mid-journey | Warn in notification; state stays ACTIVE until user acts or `PERMISSION_LOST` cancel after 10 min |
| Location services off | Warning notification + in-app banner; resume automatically when turned back on |
| No fix for 120 s | "Weak GPS signal" status; no alarm |
| Geocoding error / offline | Message + saved/recent destinations still offered |
| Backend 5xx / timeout | Keep item in queue, back off; user is not blocked |
| Backend 4xx validation error on sync | Mark queue item failed, log without personal data, surface in a "sync issues" indicator |
| Invalid state transition | Rejected and logged in dev builds; UI refreshes from stored state |
| Unexpected exception in tracking loop | Caught per fix; engine keeps running; counted for diagnostics |

## 1B.10 Backend architecture

Modular monolith (FastAPI). Each module has `router.py` (HTTP), `schemas.py` (Pydantic request/response), `service.py` (business rules), `models.py` (SQLAlchemy tables), `repository.py` (queries, always scoped by user). Cross-cutting code in `core/` (config, DB session, security, dependencies, error handlers). Modules call each other only through `service.py` functions, never through each other's tables.

---

# Part 1C – Multi-user and Tenant Design

## 1C.1 Entities

| Entity | Meaning in MVP | Future meaning |
|---|---|---|
| **User** | One person with a login | Same |
| **Tenant** | A personal workspace created automatically at registration ("Aditya's space") | Family, college, company, fleet operator |
| **Membership** | Links a user to a tenant with a role; in MVP every user has exactly one, role `owner` | Many users per tenant, several tenants per user |

## 1C.2 Roles

| Role | MVP | Can do |
|---|---|---|
| `owner` | Yes | Everything on their own data in the tenant |
| `admin` | Reserved | Manage members, view shared tenant data (future) |
| `member` | Reserved | Use the tenant, own their own journeys (future) |

## 1C.3 Data ownership

- Every private row (`saved_destinations`, `journeys`, `preferences`) has **both** `tenant_id` and `user_id`.
- In MVP, access rule = **the row's `user_id` equals the authenticated user and the user is a member of the row's `tenant_id`**.
- Future shared features will add rules per role, without changing existing rows.

## 1C.4 Authorization rules

1. The user identity comes only from the validated access token (`sub` claim). Request bodies never carry `user_id` or `tenant_id`; the server fills them in.
2. Every repository function takes a `CurrentUser` object and adds `WHERE user_id = :current_user_id` (and tenant check). There is no "get by id" without the owner filter.
3. A record that exists but belongs to someone else returns **404 Not Found** (not 403), so IDs of other users' records can't be probed.
4. Tests: every protected endpoint has a "user B cannot read/modify user A's record" test (FR-DATA-01).
5. Defence in depth: PostgreSQL row-level security is **evaluated in Phase 8** (D-11); the application-level filter is mandatory regardless.

## 1C.5 Registration and deletion

- **Register:** in one transaction create `user` → `tenant` (personal) → `membership(owner)` → default `preferences`.
- **Delete account (FR-AUTH-06):** revoke all refresh tokens, delete the user's destinations, journeys and preferences, delete membership; delete the personal tenant if it has no other members; delete the user. Hard delete in MVP (simplest, privacy-friendly).

---

# Part 1D – Database Design

## 1D.1 Entity-relationship diagram

```mermaid
erDiagram
    USERS ||--o{ TENANT_MEMBERSHIPS : has
    TENANTS ||--o{ TENANT_MEMBERSHIPS : has
    USERS ||--o{ SAVED_DESTINATIONS : owns
    TENANTS ||--o{ SAVED_DESTINATIONS : scopes
    USERS ||--o{ JOURNEYS : owns
    TENANTS ||--o{ JOURNEYS : scopes
    SAVED_DESTINATIONS |o--o{ JOURNEYS : "optional source"
    USERS ||--|| PREFERENCES : has
    USERS ||--o{ REFRESH_TOKENS : has
```

## 1D.2 PostgreSQL schema (draft DDL)

Types and constraints are the design; Alembic migrations in Phase 8 will implement them.

```sql
CREATE TABLE users (
  id             UUID PRIMARY KEY,
  name           VARCHAR(100) NOT NULL,
  email          VARCHAR(254) NOT NULL,
  password_hash  TEXT NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE UNIQUE INDEX ux_users_email_lower ON users (lower(email));

CREATE TABLE tenants (
  id          UUID PRIMARY KEY,
  name        VARCHAR(100) NOT NULL,
  kind        VARCHAR(20) NOT NULL DEFAULT 'personal'
              CHECK (kind IN ('personal','family','organization')),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenant_memberships (
  id          UUID PRIMARY KEY,
  tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id     UUID NOT NULL REFERENCES users(id)   ON DELETE CASCADE,
  role        VARCHAR(20) NOT NULL CHECK (role IN ('owner','admin','member')),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, user_id)
);
CREATE INDEX ix_memberships_user ON tenant_memberships (user_id);

CREATE TABLE saved_destinations (
  id          UUID PRIMARY KEY,                -- generated on the device
  tenant_id   UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id     UUID NOT NULL REFERENCES users(id)   ON DELETE CASCADE,
  name        VARCHAR(200) NOT NULL,
  latitude    DOUBLE PRECISION NOT NULL CHECK (latitude  BETWEEN -90  AND 90),
  longitude   DOUBLE PRECISION NOT NULL CHECK (longitude BETWEEN -180 AND 180),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_destinations_user ON saved_destinations (user_id, updated_at DESC);

CREATE TABLE journeys (
  id                     UUID PRIMARY KEY,     -- generated on the device
  tenant_id              UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  user_id                UUID NOT NULL REFERENCES users(id)   ON DELETE CASCADE,
  destination_id         UUID NULL REFERENCES saved_destinations(id) ON DELETE SET NULL,
  destination_name       VARCHAR(200) NOT NULL,          -- snapshot
  destination_latitude   DOUBLE PRECISION NOT NULL CHECK (destination_latitude  BETWEEN -90  AND 90),
  destination_longitude  DOUBLE PRECISION NOT NULL CHECK (destination_longitude BETWEEN -180 AND 180),
  alert_radius_m         INTEGER NOT NULL CHECK (alert_radius_m BETWEEN 200 AND 10000),
  status                 VARCHAR(20) NOT NULL
                         CHECK (status IN ('CREATED','ACTIVE','ALERT_TRIGGERED','COMPLETED','CANCELLED')),
  cancel_reason          VARCHAR(30) NULL,
  started_at             TIMESTAMPTZ NULL,
  alerted_at             TIMESTAMPTZ NULL,
  ended_at               TIMESTAMPTZ NULL,
  created_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at             TIMESTAMPTZ NOT NULL DEFAULT now(),
  CHECK (ended_at IS NULL OR started_at IS NULL OR ended_at >= started_at)
);
CREATE INDEX ix_journeys_user_started ON journeys (user_id, started_at DESC);

CREATE TABLE preferences (
  user_id               UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
  default_alert_radius_m INTEGER NOT NULL DEFAULT 1000 CHECK (default_alert_radius_m BETWEEN 200 AND 10000),
  alarm_sound           VARCHAR(50) NOT NULL DEFAULT 'classic',
  vibration_enabled     BOOLEAN NOT NULL DEFAULT TRUE,
  updated_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE refresh_tokens (
  id           UUID PRIMARY KEY,
  user_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash   TEXT NOT NULL UNIQUE,      -- only the hash is stored
  family_id    UUID NOT NULL,             -- detects reuse of a rotated token
  expires_at   TIMESTAMPTZ NOT NULL,
  revoked_at   TIMESTAMPTZ NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ix_refresh_user ON refresh_tokens (user_id);
```

**Design notes**
- `preferences` uses `user_id` as its key: exactly one row per user, no extra `id` needed (a small change from the blueprint).
- `journeys` stores a destination **snapshot**; `destination_id` is only a link and becomes NULL if the saved destination is deleted.
- UUID primary keys let the phone create IDs offline (idempotent sync).
- Radius range 200–10 000 m enforced in both app and database (D-03).

## 1D.3 SQLite schema (device)

```sql
-- schema version tracked with PRAGMA user_version
CREATE TABLE journeys (
  id                    TEXT PRIMARY KEY,       -- UUID
  owner_user_id         TEXT NULL,              -- NULL for guest
  destination_id        TEXT NULL,
  destination_name      TEXT NOT NULL,
  destination_latitude  REAL NOT NULL,
  destination_longitude REAL NOT NULL,
  alert_radius_m        INTEGER NOT NULL,
  status                TEXT NOT NULL,
  cancel_reason         TEXT NULL,
  started_at            INTEGER NULL,           -- epoch ms
  alerted_at            INTEGER NULL,
  ended_at              INTEGER NULL,
  updated_at            INTEGER NOT NULL
);
-- at most one running journey on the device
CREATE UNIQUE INDEX ux_one_running_journey ON journeys ((1))
  WHERE status IN ('CREATED','ACTIVE','ALERT_TRIGGERED');

CREATE TABLE saved_destinations (
  id TEXT PRIMARY KEY, owner_user_id TEXT NULL, name TEXT NOT NULL,
  latitude REAL NOT NULL, longitude REAL NOT NULL,
  updated_at INTEGER NOT NULL, deleted INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE recent_destinations (
  key TEXT PRIMARY KEY,                 -- rounded lat,lng
  name TEXT NOT NULL, latitude REAL NOT NULL, longitude REAL NOT NULL,
  last_used_at INTEGER NOT NULL
);

CREATE TABLE geocode_cache (
  query TEXT PRIMARY KEY, response_json TEXT NOT NULL, fetched_at INTEGER NOT NULL
);

CREATE TABLE preferences (
  id INTEGER PRIMARY KEY CHECK (id = 1),
  default_alert_radius_m INTEGER NOT NULL DEFAULT 1000,
  alarm_sound TEXT NOT NULL DEFAULT 'classic',
  vibration_enabled INTEGER NOT NULL DEFAULT 1,
  updated_at INTEGER NOT NULL
);

CREATE TABLE sync_queue (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  entity TEXT NOT NULL,        -- 'journey' | 'destination' | 'preferences'
  entity_id TEXT NOT NULL,
  operation TEXT NOT NULL,     -- 'upsert' | 'delete' | 'complete' | 'cancel'
  payload_json TEXT NOT NULL,
  attempts INTEGER NOT NULL DEFAULT 0,
  next_attempt_at INTEGER NOT NULL,
  last_error TEXT NULL,
  created_at INTEGER NOT NULL
);
CREATE INDEX ix_sync_due ON sync_queue (next_attempt_at);

CREATE TABLE alert_runtime (          -- recovery data for the active journey
  journey_id TEXT PRIMARY KEY,
  consecutive_inside INTEGER NOT NULL DEFAULT 0,
  triggered INTEGER NOT NULL DEFAULT 0,
  last_fix_at INTEGER NULL
);
```

Notes: the partial unique index enforces "one running journey per device" (FR-JRN-06) in the database itself. Tokens are **not** in SQLite – they live in secure storage. Location fixes are not stored.

---

# Part 1E – API Contract

Base URL `/api/v1`. JSON only. Times are ISO-8601 UTC. IDs are UUIDs. All endpoints except register/login/refresh need `Authorization: Bearer <access_token>`.

## 1E.1 Conventions

**Error format** (every 4xx/5xx):
```json
{ "error": { "code": "VALIDATION_ERROR", "message": "alert_radius_m must be between 200 and 10000",
             "details": [{ "field": "alert_radius_m", "issue": "out_of_range" }] } }
```

| Status | When |
|---|---|
| 200 OK | Read, update, idempotent repeat of a create |
| 201 Created | New resource created |
| 204 No Content | Delete, logout |
| 400 Bad Request | Malformed JSON |
| 401 Unauthorized | Missing/expired/invalid token (`code: TOKEN_EXPIRED` tells the app to refresh) |
| 404 Not Found | Not found **or not yours** |
| 409 Conflict | Email taken; same ID re-sent with different content; invalid state transition |
| 422 Unprocessable | Field validation failed |
| 429 Too Many Requests | Rate limit (login, register) |
| 500 | Unexpected server error (no internal details in the body) |

**Pagination:** `?limit=20&cursor=<opaque>` → `{ "items": [...], "next_cursor": "..." | null }`. Max limit 100.

**Idempotency:** creates use client UUIDs in the URL/body. Re-sending identical data returns 200 with the existing record; re-sending the same ID with different immutable fields returns 409.

## 1E.2 Endpoints

| Method & path | Purpose | Body → Response | Notes / errors |
|---|---|---|---|
| POST `/auth/register` | Create account | `{name, email, password}` → 201 `{user, access_token, refresh_token, expires_in}` | 409 `EMAIL_TAKEN`, 422, 429 |
| POST `/auth/login` | Log in | `{email, password}` → 200 same shape | 401 `INVALID_CREDENTIALS` (generic), 429 |
| POST `/auth/refresh` | Rotate tokens | `{refresh_token}` → 200 new pair | 401 if expired/revoked; reuse of an old token revokes its family |
| POST `/auth/logout` | Revoke refresh token | `{refresh_token}` → 204 | *added beyond blueprint* |
| GET `/users/me` | Current user | → 200 `{id, name, email, created_at}` | |
| PATCH `/users/me` | Update profile | `{name}` → 200 user | PATCH instead of PUT: partial update |
| DELETE `/users/me` | Delete account | `{password}` → 204 | *added*, FR-AUTH-06 |
| GET `/destinations` | List saved | → 200 page of `{id, name, latitude, longitude, updated_at}` | Own only |
| PUT `/destinations/{id}` | Create or update (idempotent) | `{name, latitude, longitude, updated_at}` → 201/200 | Replaces POST: client ID makes PUT natural; LWW on `updated_at` |
| DELETE `/destinations/{id}` | Delete | → 204 | 204 also if already deleted (idempotent) |
| PUT `/journeys/{id}` | Create journey record (idempotent) | `{destination_id?, destination_name, destination_latitude, destination_longitude, alert_radius_m, status, started_at}` → 201/200 | 409 if same ID, different immutable fields |
| GET `/journeys` | History | `?limit&cursor&status` → 200 page | Newest first |
| GET `/journeys/{id}` | Details | → 200 journey | 404 if not yours |
| POST `/journeys/{id}/alert` | Record alarm fired | `{alerted_at}` → 200 | *added*; state forward only |
| POST `/journeys/{id}/complete` | Finish | `{ended_at}` → 200 | Repeat → 200; backwards move → 409 `INVALID_TRANSITION` |
| POST `/journeys/{id}/cancel` | Cancel | `{ended_at, reason}` → 200 | Same rules |
| GET `/preferences` | Get prefs | → 200 `{default_alert_radius_m, alarm_sound, vibration_enabled, updated_at}` | |
| PUT `/preferences` | Replace prefs | same body → 200 | LWW on `updated_at` |
| GET `/health` | Liveness | → 200 `{status:"ok"}` | No auth |

**Changes from the blueprint's list:** destinations and journeys are created with `PUT /{id}` (idempotent, offline-friendly) instead of `POST`; profile update is `PATCH`; added logout, account deletion, journey alert and health endpoints. These are proposals for your approval (D-08).

## 1E.3 Sync behaviour

The app's `SyncService` replays `sync_queue` rows in order using the endpoints above. Rules:
- 2xx → delete queue row.
- 401 `TOKEN_EXPIRED` → refresh once, retry; if refresh fails, pause queue until login.
- 409 `INVALID_TRANSITION` → server already has a later state; mark row done and re-fetch the journey.
- 4xx (other) → mark failed, keep for inspection, don't retry forever.
- 5xx / network → back off and retry.

---

# Part 1F – Development Environment Plan

## 1F.1 Repository layout (single repository)

```text
WakeWay/
├── mobile/            React Native app (TypeScript)
│   ├── android/       native Android project (Kotlin service lives here)
│   └── src/           structure from 1B (features/, core/, shared/)
├── backend/           FastAPI app (structure from 1B.10)
│   ├── app/modules/…  app/core/…
│   ├── migrations/    Alembic
│   └── tests/
├── docs/              BLUEPRINT.md, phase1.md, test-vectors/, decisions
├── .gitignore         includes CLAUDE.md, .env, node_modules, build outputs
└── README.md
```

## 1F.2 Mobile setup decision (D-05)

| | Bare React Native (Community CLI) | Expo with development builds |
|---|---|---|
| Native Kotlin foreground service | Edit `android/` directly | Needs an Expo local module or config plugin |
| Learning Android internals | Direct, matches Phase 6 goals | Extra Expo abstraction to learn |
| Tooling convenience | Manual setup | Easier builds, OTA updates, many ready modules |
| Libraries in the plan (geolocation-service, maps, SQLite, NativeWind) | Supported | Mostly supported; some swap to Expo equivalents |

**Recommendation:** **Bare React Native with TypeScript**, because the riskiest part of the product (the foreground service) is native Android code you plan to learn and own. Re-check the React Native docs' current recommendation and library compatibility at the start of Phase 2.

## 1F.3 Tools and versions (verify exact versions in Phase 2)

| Area | Choice | Verify in Phase 2 |
|---|---|---|
| Node.js | Current LTS | Matches React Native's requirement |
| Java | JDK version required by the React Native release | `java -version` |
| Android | Android Studio, SDK, emulator + ≥2 physical devices | target/compile SDK required by Play |
| React Native | Latest stable at setup time | NativeWind, Maps, geolocation and SQLite library compatibility |
| Python | 3.12+ | |
| Backend libs | FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, psycopg 3, an Argon2 password hasher, a JWT library, pytest, httpx | Maintained versions |
| Database | PostgreSQL (current supported major) locally or via Docker | |
| Mobile test | Jest (+ React Native Testing Library) | |
| Quality | TypeScript strict, ESLint, Prettier; Ruff + mypy for Python | |

**Library decisions deferred to Phase 2 with criteria** (maintenance activity, RN-version compatibility, licence, size): SQLite library, secure-storage library, map tile provider, location library (re-check `react-native-geolocation-service` maintenance vs alternatives).

## 1F.4 Conventions

- **Branches:** `main` always works; work on `feat/…`, `fix/…`, `docs/…` branches; merge via pull request.
- **Commits:** Conventional Commits (`feat(tracking): add distance calculator`), author `AdityaAS2268`, created and pushed only with your explicit approval.
- **Code style:** TS strict mode, no `any` in engines; Python type hints everywhere.
- **Tests:** pure engines ≥ 90% line coverage; every protected endpoint has an ownership test.
- **Secrets:** `.env` ignored; `.env.example` committed with placeholders.
- **Docs:** update `phase1.md` / decision log when a decision changes.

## 1F.5 Phase 2 entry checklist

- [ ] Open questions / decisions D-01…D-11 approved or changed.
- [ ] Android Studio, SDK, JDK, Node, Python, PostgreSQL installed and versions recorded.
- [ ] Physical Android test device available with USB debugging.
- [ ] React Native setup approach confirmed (D-05).
- [ ] Repository layout agreed (1F.1).

---

# Decision log

Status **Approved** = confirmed by the project owner. **Proposed** = recommended baseline used by this document; needs approval before Phase 2.

| ID | Decision | Proposed choice | Status |
|---|---|---|---|
| D-01 | Minimum Android version (OQ-01) | Android 10 (API 29)+, confirm against RN release | Approved |
| D-02 | Login required to start a journey? (OQ-02) | No – guest mode, account for sync/backup | Approved |
| D-03 | Alert radius range (OQ-03) | 200 m – 10 km, default 1 km | Proposed |
| D-04 | Where the background engine runs | Start JS-in-foreground-service (A); port to Kotlin (B) if device tests require | Proposed |
| D-05 | Mobile setup | Bare React Native + TypeScript | Approved |
| D-06 | Journey expiry (OQ-04) | Warn at 12 h, auto-cancel at 24 h | Proposed |
| D-07 | Sync conflicts (OQ-07) | Journeys forward-only; others last-write-wins | Proposed |
| D-08 | API style changes | PUT-with-client-ID creates; PATCH profile; added logout/delete/alert/health | Proposed |
| D-09 | Alarm without response (OQ-05) / snooze (OQ-08) | Ring 1 min, repeat every 2 min ×5; no snooze | Proposed |
| D-10 | Language and units (OQ-06, OQ-09) | English, metric; strings externalised | Proposed |
| D-11 | PostgreSQL row-level security | Evaluate in Phase 8; app-level filtering mandatory | Proposed |
| D-12 | Release target (OQ-10) | Both: college demo APK first, Play Store release right after the MVP – design stays Play-compatible from Phase 2 | Approved |

# Phase 1 deliverables checklist

| Deliverable | Where |
|---|---|
| Software Requirements Specification | Part 1A |
| System architecture diagram | 1B.1 |
| Mobile module architecture | 1B.2, 1B.3, 1B.4 |
| Backend module architecture | 1B.10 |
| Multi-user / tenant design | Part 1C |
| Entity Relationship Diagram | 1D.1 |
| Database schema (PostgreSQL + SQLite) | 1D.2, 1D.3 |
| API specification | Part 1E |
| Development plan | Part 1F, decision log |
