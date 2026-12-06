# Movie Review App — Flutter

A Flutter movie-review project organized into core, data, domain, and presentation layers.

## Architecture
- `lib/core/` — shared application utilities
- `lib/data/` — data sources and repository implementations
- `lib/domain/` — domain models and business rules
- `lib/presentation/` — screens and UI components
- `lib/main.dart` — application entry point

## Technology
- Flutter and Dart
- Dependencies are defined in `pubspec.yaml`

## Getting Started
```bash
git clone https://github.com/nurul-00/Movie_Review_App.git
cd Movie_Review_App
flutter pub get
flutter run
```

## Development Checks
```bash
flutter analyze
flutter test
```

## API and Attribution
If the application consumes a movie database API, review its key-management and attribution requirements. Never commit private API keys or tokens. Confirm the current data provider and supported features from the data layer.

## Status
Educational Flutter project. No license is currently specified.
