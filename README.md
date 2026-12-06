# WakeWay

**Never miss your destination again.**

WakeWay is an Android-first mobile app for people travelling by bus, train or other public transport. Pick a destination, set an alert radius (for example 500 m, 1 km or 2 km), start the journey, and lock your phone. WakeWay tracks your location on the device and sounds an alarm when you enter the radius, even without an internet connection.

## Planned stack

| Area | Technology |
|---|---|
| Mobile app | React Native + TypeScript, NativeWind, React Navigation |
| Maps and search | React Native Maps, OpenStreetMap, Nominatim |
| Location | react-native-geolocation-service, Haversine distance (geolib) |
| Background tracking | Android Foreground Service |
| Local storage | SQLite |
| Backend | Python + FastAPI |
| Server database | PostgreSQL |

## Core principle

The on-device tracking and alert engine is the product. Maps, accounts, history and the backend support it, but an already-started journey must keep tracking and trigger its alert even if they are unavailable.

## Status

- **Phase 0 – Technology fundamentals:** done
- **Phase 1 – Requirements and system design:** next

See [docs/BLUEPRINT.md](docs/BLUEPRINT.md) for the full project blueprint: architecture, data model, API plan, phases and MVP scope.
