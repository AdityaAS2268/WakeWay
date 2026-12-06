# WakeWay – Complete Project Blueprint

**Tagline:** Never miss your destination again.

## 1. Project Overview

### 1.1 Problem Statement

People travelling by buses, trains, and other forms of public transportation may fall asleep or lose track of their journey and miss their destination.

WakeWay aims to solve this problem by monitoring the user's current geographical location and triggering an alert when they enter a predefined radius around their selected destination.

### 1.2 Proposed Solution

WakeWay is a mobile application that allows users to:

1. Search for and select their destination.
2. Configure a custom alert radius, such as 500 metres, 1 kilometre, or 2 kilometres.
3. Start journey tracking.
4. Minimize the application or lock their phone while travelling.
5. Receive an alert when they enter the configured destination radius.

The application should support background tracking, offline operation, battery optimization, and secure multi-user data management.

### 1.3 Primary Objective

The core objective is to build a reliable, modular, offline-capable mobile application that can track a user's location and trigger destination alerts without requiring continuous internet connectivity or keeping the application open on the screen.

**Platform limitation:** The application can continue operating with the screen locked or app minimized, subject to Android restrictions and permissions. It cannot operate while the phone is completely powered off. Recovery after a device restart will be attempted using persisted journey information and Android boot handling, subject to platform restrictions.

---

# 2. Technology Stack

The following technologies have been selected based on functionality, maintainability, extensibility, and preference for free or open-source solutions.

## 2.1 Mobile Application

### React Native
**Purpose:** Building the mobile application.

Used for:
- Application screens.
- UI components.
- Application logic.
- Screen interactions.
- Integration with native device capabilities.

Reason for selection:
- Existing knowledge of React and TypeScript can be reused.
- Supports Android and iOS development.
- Provides access to native platform capabilities.
- Suitable for building a cross-platform mobile application.

### TypeScript
**Purpose:** Type safety and maintainability.

Used for:
- Defining application data models.
- Defining interfaces and types.
- Type-safe API communication.
- Reducing runtime errors.
- Maintaining consistency between modules.

### NativeWind
**Purpose:** Styling the React Native application.

Used for:
- Utility-based styling.
- Consistent UI design.
- Reusable styling patterns.
- Reducing repetitive styling code.

### React Navigation
**Purpose:** Application navigation.

Used for:
- Stack navigation.
- Bottom-tab navigation.
- Screen transitions.
- Authentication navigation.
- Journey-related navigation.

Proposed navigation flow:

Splash Screen → Login/Registration → Home → Destination Search → Journey Configuration → Tracking → Alarm.

Additional screens:
- History.
- Profile.
- Settings.
- Saved Destinations.

## 2.2 Maps and Location

### OpenStreetMap (OSM)
**Purpose:** Geographic map data.

Provides:
- Roads.
- Buildings.
- Railway stations.
- Bus stations.
- Points of interest.
- Geographic information.

### React Native Maps
**Purpose:** Displaying and interacting with maps.

Used for:
- Displaying maps.
- Zooming and panning.
- Showing current location.
- Displaying destination markers.
- Displaying alert-radius circles.
- Map interactions.

React Native Maps is the map-rendering component. It does not independently provide destination search, GPS tracking, or distance calculations.

### Nominatim
**Purpose:** Destination search and geocoding.

Used for:
- Forward geocoding: Place name to coordinates.
- Reverse geocoding: Coordinates to address or place name.

Example:

Input: Salem Junction

Output:
- Latitude.
- Longitude.
- Place information.

The public Nominatim service has usage policies and rate limits. We must respect its policies, cache results appropriately, and evaluate an alternative or self-hosted solution before production-scale use.

### react-native-geolocation-service
**Purpose:** Obtaining the device's current location.

Used for:
- Requesting location updates.
- Obtaining latitude and longitude.
- Receiving accuracy information.
- Receiving speed and bearing where available.
- Continuous location tracking.

The library communicates with Android location services. It does not directly communicate with GPS satellites.

### geolib / Haversine Formula
**Purpose:** Calculating geographic distance.

Used for:
- Calculating the distance between current location and destination.
- Comparing the calculated distance against the alert radius.
- Supporting destination proximity detection.

The Haversine formula calculates approximate straight-line distance over the Earth's surface. It does not calculate the distance remaining along a road or railway route.

## 2.3 Background Tracking

### Android Foreground Service
**Purpose:** Maintaining location tracking when the application is not visible.

Used for:
- Background location tracking.
- Screen-locked tracking.
- Persistent tracking notification.
- Maintaining the active tracking operation.

Required considerations:
- Background location permissions.
- Foreground service permissions and service types.
- Notification permissions.
- Android background execution restrictions.
- Battery optimization.
- Service lifecycle management.
- Process recovery.
- Device reboot recovery where permitted.

Advanced topics to learn during this phase:
- Kotlin fundamentals.
- Android Services.
- Foreground Service lifecycle.
- Android permissions.
- Broadcast Receivers.
- Android location APIs.
- Background execution restrictions.

## 2.4 Local Storage

### SQLite
**Purpose:** Local database for offline functionality.

Used for:
- Storing active journey information.
- Storing destination coordinates.
- Storing alert radius.
- Caching destinations.
- Storing local journey state.
- Maintaining pending synchronization records.
- Recovering tracking configuration after application interruption.

The application must not depend on the backend for continuous location tracking or alert triggering.

## 2.5 Backend

### Python + FastAPI
**Purpose:** Backend API development.

Used for:
- User registration.
- User authentication.
- User profile management.
- Saved destination management.
- Journey metadata.
- Journey history.
- User preferences.
- Offline data synchronization.

Reason for selection:
- Python-based.
- Supports modular backend architecture.
- Provides automatic API documentation.
- Supports request validation and type hints.
- Suitable for REST API development.

The backend will not continuously calculate the user's distance from their destination. This operation will be performed locally on the mobile device.

## 2.6 Server Database

### PostgreSQL
**Purpose:** Centralized persistent database.

Used for:
- User accounts.
- Tenant information.
- Saved destinations.
- Journey records.
- Journey history.
- User preferences.
- Account-related information.

### PostgreSQL vs SQLite

| PostgreSQL | SQLite |
|---|---|
| Server-side database | Device-side database |
| Shared across authenticated devices | Stored locally |
| Stores persistent account information | Stores active journey information |
| Supports multi-user access | Supports offline operation |
| Accessed through backend APIs | Accessed directly by mobile application |

## 2.7 Development Tools

- Git – Version control.
- GitHub – Remote repository and collaboration.
- Visual Studio Code – Development environment.
- Android Studio – Android SDK, emulator and native debugging.
- Postman or equivalent API client – API testing.
- Swagger UI – FastAPI API documentation.

---

# 3. Overall System Architecture

## 3.1 High-Level Architecture

```text
                 MOBILE APPLICATION
                 React Native + TypeScript
                           |
          +----------------+----------------+
          |                |                |
          v                v                v
     Location Engine  Journey Engine   UI / Navigation
          |                |
          v                v
     Tracking Engine  Journey State
          |
          v
    Distance Calculator
          |
          v
      Alert Evaluator
          |
          v
    Notification Engine
          |
          +------> Sound
          +------> Vibration
          +------> Full-screen Alert
          +------> Smartwatch (Future)

          MOBILE LOCAL DATABASE
                  SQLite
                    |
                    |
              HTTPS / REST
                    |
                    v
             FASTAPI BACKEND
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
      Auth      Destinations  Journeys
        |           |           |
        +-----------+-----------+
                    |
                    v
               POSTGRESQL
```

The mobile application will also communicate with:
- Android location APIs for current location.
- Nominatim for destination search.
- An appropriate map tile provider for map display.

## 3.2 Architectural Principles

The application should follow these principles:

1. Separation of concerns.
2. High cohesion within individual modules.
3. Low coupling between modules.
4. Clear module responsibilities.
5. Offline-first core tracking.
6. Secure user data isolation.
7. Reusable and replaceable components.
8. Independent testing of business logic.

Important architectural rule:

- UI should not know how GPS works.
- GPS should not know how alarms work.
- Alarm logic should not know how journeys are stored.
- Backend should not handle real-time location tracking.
- Database should not contain application business logic.

## 3.3 Modular Mobile Architecture

Proposed directory structure:

```text
src/
│
├── features/
│   │
│   ├── auth/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── destinations/
│   │   ├── screens/
│   │   ├── components/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── journey/
│   │   ├── screens/
│   │   ├── services/
│   │   ├── models/
│   │   └── types/
│   │
│   ├── tracking/
│   │   ├── services/
│   │   ├── providers/
│   │   ├── engines/
│   │   └── types/
│   │
│   ├── notifications/
│   │   ├── services/
│   │   ├── handlers/
│   │   └── types/
│   │
│   ├── history/
│   ├── profile/
│   └── settings/
│
├── core/
│   ├── navigation/
│   ├── storage/
│   ├── networking/
│   ├── permissions/
│   └── config/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── utils/
│   └── types/
│
└── App.tsx
```

## 3.4 Modular Backend Architecture

We will initially use a modular monolith rather than microservices.

All backend modules will run as one application but maintain clear internal boundaries.

Proposed structure:

```text
backend/
│
├── modules/
│   │
│   ├── auth/
│   │   ├── router.py
│   │   ├── service.py
│   │   ├── schemas.py
│   │   └── models.py
│   │
│   ├── users/
│   ├── tenants/
│   ├── destinations/
│   ├── journeys/
│   ├── history/
│   └── preferences/
│
├── core/
│   ├── config.py
│   ├── security.py
│   ├── database.py
│   └── dependencies.py
│
├── migrations/
│
└── main.py
```

Microservices are not necessary for the initial version. We can extract individual services later if actual scalability or operational requirements justify it.

---

# 4. Multi-user and Tenant Management

Multi-user management is a core architectural requirement.

Every user must have their own account and private data.

## 4.1 Multi-user Requirements

Each user should have:
- Their own account.
- Their own saved destinations.
- Their own journey history.
- Their own preferences.
- Their own active journey.

One user must never be able to access another user's private records without authorization.

## 4.2 Tenant Architecture

A tenant represents an isolated customer, organization, or account boundary.

For the MVP, we can treat each individual user as their own tenant conceptually, while designing the database to support a future tenant hierarchy.

Future possibilities:
- Family accounts.
- University accounts.
- Organization accounts.
- Fleet operators.
- Shared journey management.

Proposed structure:

```text
Tenant
  |
  +------ User A
  |
  +------ User B
  |
  +------ User C
```

## 4.3 Data Isolation

Every protected backend query must be scoped to the authenticated user's permissions.

Example:

```sql
SELECT *
FROM saved_destinations
WHERE user_id = current_authenticated_user_id;
```

The backend must derive the authenticated user identity from the validated authentication context rather than trusting a user ID supplied by the client.

PostgreSQL row-level security can be considered as an additional protection layer.

---

# 5. Core Application Workflow

## 5.1 Journey Initialization

Example:

```text
Destination: Salem Junction

Latitude: 11.6643
Longitude: 78.1460

Alert Radius: 1000 metres
```

When the user starts tracking:

1. Validate the selected destination.
2. Validate the alert radius.
3. Request required location permissions.
4. Check location service availability.
5. Create an active journey.
6. Save journey information in SQLite.
7. Start the background tracking mechanism.
8. Display an ongoing tracking notification.

## 5.2 Location Tracking

The location provider supplies periodic location updates.

Example:

```text
Location Update 1:
Latitude: 11.5000
Longitude: 78.1000

Location Update 2:
Latitude: 11.5100
Longitude: 78.1100

Location Update 3:
Latitude: 11.5200
Longitude: 78.1200
```

The tracking engine receives these updates and validates:
- Coordinate validity.
- Location accuracy.
- Timestamp freshness.
- Journey status.

## 5.3 Distance Calculation

The distance calculator receives:
- Current latitude and longitude.
- Destination latitude and longitude.

It calculates the distance using Haversine or a tested geolib implementation.

Example:

```text
Current Distance: 3500 metres
Alert Radius: 1000 metres

3500 <= 1000?

False
```

Tracking continues until a reliable location measurement satisfies the alert condition.

## 5.4 Alert Evaluation

The alert evaluator must handle:
- Poor GPS accuracy.
- GPS fluctuations.
- Duplicate location updates.
- Multiple alert triggers.
- Invalid or stale location fixes.

We will implement:
- Accuracy validation.
- Entry-condition debouncing.
- Duplicate-trigger prevention.
- Journey state validation.

## 5.5 Journey State Management

Proposed journey states:

```text
CREATED
   |
   v
ACTIVE
   |
   v
ALERT_TRIGGERED
   |
   v
COMPLETED
```

A separate CANCELLED state will handle journeys stopped before completion.

State transitions will be explicitly defined during system design.

## 5.6 Alarm System

The tracking engine should not directly implement alarm functionality.

Instead, the alert evaluator emits an event:

```typescript
{
  type: "DESTINATION_APPROACHING",
  journeyId: "journey-123",
  destinationName: "Salem Junction"
}
```

The notification engine handles the event and activates:
- Alarm sound.
- Vibration.
- Notification.
- Full-screen alert where permitted.
- Alarm controls.

Potential future notification methods:
- Smartwatch notifications.
- Wearable device alerts.
- Additional notification channels.

---

# 6. Database Design

We will use PostgreSQL for centralized data and SQLite for local device data.

## 6.1 PostgreSQL Tables

Initial logical database design:

### users

```text
users
-----
id
name
email
password_hash
created_at
updated_at
```

### tenants

```text
tenants
-------
id
name
created_at
```

### tenant_memberships

```text
tenant_memberships
------------------
id
tenant_id
user_id
role
created_at
```

### saved_destinations

```text
saved_destinations
------------------
id
user_id
name
latitude
longitude
created_at
```

### journeys

```text
journeys
--------
id
user_id
destination_id
destination_name
destination_latitude
destination_longitude
alert_radius
status
started_at
ended_at
```

The journey should retain a snapshot of the destination name and coordinates so that historical records remain meaningful even if the saved destination is modified or deleted.

### preferences

```text
preferences
-----------
id
user_id
alarm_sound
vibration_enabled
default_alert_radius
created_at
updated_at
```

Additional event/history tables, constraints, indexes, foreign keys and database types will be finalized during Phase 1.

## 6.2 SQLite Tables

Initial local database requirements:

### active_journey

```text
active_journey
--------------
id
destination_name
destination_latitude
destination_longitude
alert_radius
status
started_at
last_updated_at
```

Other local data:
- Cached destinations.
- User preferences.
- Pending synchronization records.
- Journey state and recovery information.

---

# 7. API Design

The mobile application will communicate with FastAPI through REST APIs.

Initial API proposal:

| Method | Endpoint | Responsibility |
|---|---|---|
| POST | /api/v1/auth/register | Register user |
| POST | /api/v1/auth/login | Authenticate user |
| POST | /api/v1/auth/refresh | Refresh access token |
| GET | /api/v1/users/me | Get current user |
| PUT | /api/v1/users/me | Update profile |
| POST | /api/v1/destinations | Save destination |
| GET | /api/v1/destinations | Get saved destinations |
| DELETE | /api/v1/destinations/{id} | Delete destination |
| POST | /api/v1/journeys | Create journey record |
| GET | /api/v1/journeys | Get user's journeys |
| GET | /api/v1/journeys/{id} | Get journey details |
| POST | /api/v1/journeys/{id}/complete | Complete journey |
| POST | /api/v1/journeys/{id}/cancel | Cancel journey |
| GET | /api/v1/preferences | Get preferences |
| PUT | /api/v1/preferences | Update preferences |

The API contracts will be finalized before implementation.

Important API design considerations:
- Authentication.
- Authorization.
- Request validation.
- Response validation.
- Error handling.
- Idempotency.
- Retry handling.
- User-scoped access.
- Offline synchronization.

---

# 8. Offline-First Architecture

Offline operation is a core requirement.

The application must be able to continue tracking and trigger the alert without requiring an internet connection after journey initialization.

## 8.1 Online Journey Initialization

```text
User selects destination
        |
        v
Fetch destination coordinates
        |
        v
Create journey locally
        |
        v
Attempt backend synchronization
        |
        v
Start location tracking
        |
        v
Calculate distance locally
        |
        v
Trigger alarm locally
```

## 8.2 Offline Operation

```text
Internet disconnected
        |
        v
Location updates continue
        |
        v
Distance calculated locally
        |
        v
Alert evaluated locally
        |
        v
Alarm triggered locally
        |
        v
Journey state stored locally
        |
        v
Internet restored
        |
        v
Pending changes synchronized
```

The core tracking workflow must not depend on backend connectivity.

Synchronization must handle:
- Duplicate submissions.
- Interrupted uploads.
- Conflicting journey states.
- Expired authentication tokens.
- Journeys completed while offline.

For the MVP, we will use a local pending-sync queue, retry logic and stable journey IDs.

---

# 9. Project Development Stages

## Phase 0 – Technology Fundamentals

**Status: Completed**

Topics covered:
- React Native fundamentals.
- React Native vs React.js.
- Components, JSX, props and state.
- Hooks.
- TypeScript fundamentals.
- NativeWind.
- React Navigation.
- GPS and geographic coordinates.
- Trilateration.
- Haversine formula.
- OpenStreetMap.
- React Native Maps.
- Nominatim.
- react-native-geolocation-service.
- Android Foreground Service concepts.
- Background location concepts.
- Local storage concepts.
- Separation of concerns.
- High-level application architecture.

Advanced concepts will be introduced when they become relevant during implementation.

## Phase 1 – Requirements and System Design

**Status: Next phase**

### Phase 1A – Requirements Analysis

Functional requirements:
- Registration and login.
- Destination search.
- Destination selection.
- Alert-radius configuration.
- Start and stop journey.
- GPS tracking.
- Background tracking.
- Alarm triggering.
- Journey history.
- Saved destinations.
- User preferences.

Non-functional requirements:
- Reliability.
- Battery efficiency.
- Offline operation.
- Data privacy.
- Security.
- Maintainability.
- Extensibility.
- Performance.
- Multi-user isolation.

### Phase 1B – Architecture Design

Finalize:
- Mobile architecture.
- Backend architecture.
- Module responsibilities.
- Communication between modules.
- Data flow.
- Authentication flow.
- Offline behaviour.
- Error handling.

### Phase 1C – Multi-user and Tenant Design

Finalize:
- User entity.
- Tenant entity.
- Tenant memberships.
- User roles.
- Data isolation.
- Authorization rules.

### Phase 1D – Database Design

Create:
- Entity Relationship Diagram.
- PostgreSQL schema.
- SQLite schema.
- Table relationships.
- Constraints.
- Indexes.
- Data ownership rules.

### Phase 1E – API Contract Design

Define:
- Endpoints.
- Request structures.
- Response structures.
- HTTP status codes.
- Authentication requirements.
- Validation rules.
- Error responses.
- Retry and idempotency behaviour.

### Phase 1F – Development Environment Planning

Finalize:
- React Native project setup.
- FastAPI project setup.
- PostgreSQL configuration.
- SQLite integration approach.
- Git repository.
- Folder structure.
- Development conventions.

**Phase 1 Deliverables:**
- Software Requirements Specification.
- System architecture diagram.
- Mobile module architecture.
- Backend module architecture.
- Entity Relationship Diagram.
- Database schema.
- API specification.
- Development plan.

## Phase 2 – Development Environment and Project Foundation

Tasks:
1. Initialize React Native project.
2. Configure TypeScript.
3. Configure NativeWind.
4. Set up React Navigation.
5. Initialize FastAPI backend.
6. Configure PostgreSQL.
7. Configure SQLite.
8. Set up environment variables.
9. Initialize Git and GitHub.
10. Establish folder structures.

**Deliverable:** Working mobile and backend project foundations.

## Phase 3 – Mobile Application Foundation

Build:
- Splash screen.
- Login screen.
- Registration screen.
- Home screen.
- Destination search screen.
- Journey configuration screen.
- Tracking screen.
- Alarm screen.
- History screen.
- Profile screen.
- Settings screen.

Create reusable UI components:
- Button.
- InputField.
- DestinationCard.
- RadiusSelector.
- MapMarker.
- JourneyStatusCard.
- AlarmControls.

**Deliverable:** Navigable mobile application with basic UI.

## Phase 4 – Maps and Destination Search

Tasks:
1. Integrate React Native Maps.
2. Configure the selected map tile provider.
3. Display the map.
4. Implement destination search.
5. Integrate Nominatim.
6. Display search results.
7. Allow destination selection.
8. Store destination coordinates.
9. Display destination markers.
10. Cache recently selected destinations.

**Deliverable:** Working map integration and destination search.

## Phase 5 – GPS and Tracking Engine

Implement:

```text
LocationProvider
      |
      v
TrackingEngine
      |
      v
DistanceCalculator
      |
      v
AlertEvaluator
      |
      v
JourneyStateManager
```

Tasks:
- Request location updates.
- Handle location permissions.
- Validate coordinates.
- Validate accuracy and timestamps.
- Calculate geographic distance.
- Compare distance with alert radius.
- Manage journey states.
- Prevent duplicate alerts.
- Introduce mock location providers for testing.

**Deliverable:** Working foreground tracking and distance evaluation.

## Phase 6 – Background Tracking

Tasks:
- Implement Android Foreground Service.
- Configure background location permissions.
- Implement persistent tracking notification.
- Handle service lifecycle.
- Persist active journey information.
- Implement process recovery handling.
- Attempt reboot recovery where Android permits it.

Advanced topics:
- Kotlin fundamentals.
- Android Services.
- Foreground Service lifecycle.
- Android permissions.
- Broadcast Receivers.
- Android location APIs.
- Background execution restrictions.

**Deliverable:** Background tracking that works with the screen locked and app minimized, with tested recovery behaviour.

## Phase 7 – Alarm and Notification System

Tasks:
- Implement alarm sound.
- Implement vibration.
- Implement persistent notification.
- Create alarm screen.
- Add stop-alarm functionality.
- Manage alert states.
- Prevent duplicate triggering.

Evaluate Notifee and native Android functionality for the required notification behaviour.

**Deliverable:** Working destination alarm system.

## Phase 8 – Backend and Multi-user Management

Tasks:
1. Configure database connection.
2. Implement user registration.
3. Implement password hashing.
4. Implement authentication.
5. Implement token management.
6. Implement profile APIs.
7. Implement destination APIs.
8. Implement journey APIs.
9. Implement history APIs.
10. Implement preferences APIs.
11. Implement tenant and membership authorization.

**Deliverable:** Functional backend with secure multi-user data isolation.

## Phase 9 – Offline Support and Synchronization

Tasks:
- Persist journey information locally.
- Support offline tracking.
- Support offline alarm triggering.
- Record journey completion locally.
- Maintain pending synchronization records.
- Synchronize when connectivity returns.
- Handle duplicate requests.
- Handle synchronization failures.

**Deliverable:** Offline-capable application with reliable synchronization.

## Phase 10 – Testing and Reliability

Test scenarios:

| Scenario | Expected result |
|---|---|
| Destination selected | Correct coordinates stored |
| Journey started | Tracking begins |
| Screen locked | Tracking continues |
| App minimized | Tracking continues |
| Internet disconnected | Local tracking continues |
| Destination radius entered | Alert triggers |
| Poor GPS accuracy | Unreliable fix does not blindly trigger |
| Duplicate location updates | Alarm does not repeatedly trigger |
| App process interrupted | Recovery behaviour is tested |
| Phone restarted | Active journey recovery is attempted |
| User logs out | User-specific data is handled safely |
| User B requests User A's history | Access is denied |

Additional testing:
- Battery consumption.
- GPS accuracy.
- Performance.
- Device compatibility.
- Permission handling.
- Error recovery.

**Deliverable:** Tested and reliable application.

## Phase 11 – Deployment and Documentation

Tasks:
- Generate Android release build.
- Deploy FastAPI backend.
- Configure production PostgreSQL.
- Configure environment variables.
- Configure HTTPS.
- Set up logging and monitoring.
- Prepare privacy policy.
- Document application permissions.
- Prepare installation documentation.
- Prepare architecture documentation.

**Deliverable:** Deployable WakeWay application.

## Phase 12 – Future Enhancements

Potential future features:

1. Route-aware alerts.
2. Smart alert-radius adjustment.
3. Estimated arrival-time prediction.
4. Smartwatch integration.
5. Android Auto integration.
6. Shared live journeys.
7. Offline maps.
8. Emergency contact notifications.
9. Family and organization accounts.

These features will be considered after the core MVP is reliable.

---

# 10. Battery Optimization

GPS tracking can consume significant battery power.

We should avoid requesting maximum location accuracy at the shortest possible interval throughout the entire journey.

Potential optimization techniques:
- Configure appropriate location accuracy.
- Adjust location update intervals.
- Use minimum movement thresholds.
- Consider current travel speed.
- Consider distance from destination.
- Avoid unnecessary backend requests.
- Avoid unnecessary database writes.
- Stop tracking when a journey ends.

Initial experimental values:
- Location updates around every 5–10 seconds.
- Minimum movement thresholds around 20–50 metres.

These are starting values for testing, not fixed production requirements.

The final configuration must be measured on real devices.

---

# 11. Location Accuracy and Alert Reliability

GPS measurements are not perfectly accurate.

For example, the reported distance may fluctuate:

```text
950 metres
1050 metres
980 metres
1020 metres
```

This can happen even when the user is moving steadily.

Therefore, the alert engine must consider:
- Location accuracy.
- Timestamp freshness.
- Previous location measurements.
- Entry conditions.
- Duplicate-trigger prevention.

The application should not blindly trigger an alarm based on one unreliable location update.

---

# 12. Straight-line Distance vs Route Distance

The MVP will use Haversine distance.

This represents approximate straight-line geographic distance.

It does not represent the distance remaining along a road or railway track.

For example, a user might be 800 metres away from a railway station geographically, but the train may still need to travel several kilometres along the railway track.

Therefore, the MVP will explicitly provide a geographic proximity alert.

Route-aware arrival prediction will be a separate future enhancement.

---

# 13. Background Tracking Reliability

Android may restrict or terminate background processes depending on:
- Android version.
- Permissions.
- Manufacturer-specific battery management.
- Force-stop behaviour.
- Process termination.
- Device restart.

A Foreground Service improves the ability to continue background work but does not guarantee uninterrupted operation under all conditions.

We must test on multiple real Android devices.

---

# 14. Security and Privacy

Security requirements:
- HTTPS communication.
- Secure password hashing.
- Access-token and refresh-token handling.
- Backend authorization.
- User-scoped database queries.
- Secure storage of authentication credentials.
- Request validation.
- Appropriate logging.
- Protection against unauthorized data access.

Privacy requirements:
- Explain why location permission is required.
- Clearly indicate when tracking is active.
- Minimize location data collection.
- Avoid unnecessary continuous location uploads.
- Explain what data is stored and synchronized.
- Allow users to stop tracking.
- Support account and data deletion.

Continuous location tracking and distance calculations should remain on the device unless a future feature explicitly requires otherwise.

---

# 15. MVP Scope

The first release should focus on the core use case.

## Mobile Application

- User registration and login.
- Destination search.
- Destination selection.
- Configurable alert radius.
- Map display.
- Start and stop tracking.
- GPS tracking.
- Distance calculation.
- Background tracking.
- Alarm sound.
- Vibration.
- Journey history.
- User profile.
- User preferences.

## Backend

- Authentication.
- User management.
- Tenant-ready data model.
- Saved destinations.
- Journey records.
- Journey history.
- User preferences.
- Secure user data isolation.

## Reliability

- SQLite persistence.
- Offline tracking.
- Offline alert triggering.
- Synchronization when internet returns.
- Background recovery handling.
- Basic battery optimization.

Features excluded from the initial MVP:
- AI-based ETA prediction.
- Route-based distance calculation.
- Smartwatch application.
- Android Auto.
- Shared live journeys.
- Offline map downloads.
- Complex organizational tenant administration.

---

# 16. Development Timeline

Estimated timeline for a single developer working consistently:

| Week | Focus |
|---|---|
| Week 1 | Requirements and system design |
| Week 2 | Project setup and mobile foundation |
| Week 3 | Maps and destination search |
| Week 4 | GPS and tracking engine |
| Week 5 | Background tracking and alarm system |
| Week 6 | Backend and multi-user management |
| Week 7 | Offline support and synchronization |
| Week 8 | Testing, reliability and deployment |

This is an approximate planning estimate. Native Android development, background tracking reliability and real-device testing may require additional time.

---

# 17. Development Methodology

We will follow a structured, mentor-guided development approach.

For every phase:

1. Understand the objective.
2. Learn the concepts required.
3. Understand the selected technologies.
4. Design the module.
5. Implement incrementally.
6. Test independently.
7. Integrate with other modules.
8. Review and improve the implementation.

We will not simply write large amounts of code without understanding the architecture.

For example, during the GPS implementation phase, we will first build and test the LocationProvider, then the DistanceCalculator, then the AlertEvaluator, and finally integrate them into the TrackingEngine.

Advanced topics will be introduced when they become relevant to the implementation.

---

# 18. Remaining Technical Decisions

The following implementation choices still need to be finalized:

| Decision | Current Direction |
|---|---|
| Mobile framework | React Native |
| Programming language | TypeScript |
| Target platform | Android-first |
| Project setup | Bare React Native or Expo with native development builds |
| Styling | NativeWind |
| Navigation | React Navigation |
| Maps | React Native Maps |
| Map data | OpenStreetMap |
| Map tile provider | To be finalized |
| Destination search | Nominatim initially |
| Location library | react-native-geolocation-service |
| Distance calculation | geolib / Haversine |
| Background tracking | Android Foreground Service |
| Notification system | Notifee and/or native Android |
| Local database | SQLite |
| Backend | Python + FastAPI |
| Server database | PostgreSQL |
| Authentication | Token-based authentication |
| Architecture | Modular mobile application + modular backend monolith |
| Version control | Git + GitHub |

These decisions will be finalized during Phase 1 and Phase 2.

---

# 19. Current Project Status and Next Step

**Completed:**
- Phase 0 – Technology Fundamentals.

**Next:**
- Phase 1 – Requirements and System Design.

Phase 1 will be divided into:

1. 1A – Requirements Analysis.
2. 1B – System Architecture Design.
3. 1C – Multi-user and Tenant Design.
4. 1D – Database Design.
5. 1E – API Contract Design.
6. 1F – Development Environment Planning.

We should complete the system design before moving into substantial implementation.

## Final Architectural Direction

The current baseline for WakeWay is:

- React Native + TypeScript for the mobile application.
- Android-first development.
- FastAPI + PostgreSQL for backend services.
- SQLite for local persistence.
- React Native Maps with an appropriate OpenStreetMap-based map provider.
- Nominatim for initial destination search.
- On-device GPS tracking.
- On-device Haversine distance calculation.
- On-device alert evaluation.
- Android Foreground Service for background tracking.
- Modular mobile and backend architecture.
- Tenant-ready, authenticated, user-isolated data.
- Offline-first core tracking and alert functionality.

**Most important architectural principle:**

The central product is the on-device tracking and alert engine. Maps, authentication, history and backend services support the product, but they should never become dependencies that prevent an already-started journey from tracking and triggering an alert.
