# LandSnap

**A Flutter digital land-record management system with interactive GIS mapping.**

LandSnap digitises land parcel records that are traditionally kept on paper. Users can search parcels by Khasra number, tap a polygon on the map to view its record, and switch between map layers. Admins can add new records and edit parcel boundaries by dragging polygon points directly on the map. The app also previews how a parcel could be subdivided into 2–4 parts, calculating area in m²/ft² and labelling boundary distances.


## Screenshots

App screenshots are being added. Planned shots: login, user dashboard, map explorer with a selected parcel, Khasra-number search, admin polygon editing, and subdivision preview.

## Features

- **Role-based access** — Firebase Authentication with separate admin and user roles
- **Real-time records** — land parcels stored and synced through Cloud Firestore
- **Interactive GIS map** — flutter_map with OpenStreetMap, satellite, terrain, and light layers
- **Khasra-number search** and tap-to-select land polygons with record details
- **Admin tools** — create land records and edit parcel boundaries by dragging points on the map
- **Location search** — geocoding through the Nominatim API
- **Subdivision preview** — split a parcel into 2–4 parts with calculated area (m²/ft²) and boundary-distance labels
- **GeoJSON pipeline** — parsing bundled GeoJSON parcel data and migrating it into Firestore
- **Accessibility** — adjustable font-size settings persisted with SharedPreferences

## Tech stack

| Area | Technology |
|---|---|
| App | Flutter, Dart |
| Authentication | Firebase Authentication (role-based) |
| Database | Cloud Firestore (real-time) |
| Maps / GIS | flutter_map, OpenStreetMap, GeoJSON, latlong2 |
| APIs | Nominatim geocoding (REST), http |
| Local storage | SharedPreferences |

## Project structure

```text
lib/
├── auth/       # Login, signup, auth gate, role routing
├── admin/      # Admin dashboard, add/view land, polygon editor
├── user/       # User dashboard, map explorer, Khasra search, settings
├── models/     # Land parcel / polygon feature model
├── services/   # Firestore repository, GeoJSON migration, geometry services
├── widgets/    # Shared accessible-text widget
└── main.dart
```

## Getting started

### Prerequisites

- Flutter SDK (Dart `>=3.5.0 <4.0.0`)
- A Firebase project with Authentication (email/password) and Cloud Firestore enabled

### Setup

```bash
git clone https://github.com/shahabullah-shah-trimzi/Land-snap-app.git
cd Land-snap-app
flutter pub get
```

Configure Firebase for your own project — configuration files are intentionally not committed:

- Android: add `google-services.json` to `android/app/`
- iOS: add `GoogleService-Info.plist` to `ios/Runner/`

Then run:

```bash
flutter run
```

### Firestore data model

- `users/{uid}` — user profile and `role` (`admin` or `user`)
- `lands/{khasraNumber}` — parcel record: owner, area detail/type, Khata number, and polygon geometry

> **Security note:** enforce admin-only writes with Firestore Security Rules based on the user's role. Client-side role routing alone is not access control.

## Roadmap

- Automated tests (unit tests for geometry/area calculation, widget tests for key screens)
- Firestore Security Rules committed and documented
- Screenshots and a short demo video
- Offline map/record caching

## Authors

**Shahabullah Shah** and **Shujahat Khan**

Final-year project, BS Software Engineering, COMSATS University Islamabad, Abbottabad Campus.
