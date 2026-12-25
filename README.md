# Bedrock Weather & Hazard App

A Flutter application for real-time weather, earthquake, and crowd-sourced hazard alerts in Abbottabad, Pakistan. Features:
- Firebase/Firestore sync with robust offline fallbacks.
- Admin control panel for moderation, user management, and system broadcasts.
- System advisory banner, dynamic map UI, and ML-powered weather weighting.
- Comprehensive comments added throughout the codebase.

## Getting Started
```bash
flutter pub get
flutter run
```

## Repository Structure
- `lib/` — core, data, domain, and presentation layers.
- `test/` — widget and unit tests.
- `functions/` — Firebase Cloud Functions fallback caching.
- `firebase.json`, `firestore.rules`, `firestore.indexes.json`, `storage.rules` — Firebase config and security rules.
- `todo.md` — implementation plan and future tasks.

## Documentation
- [Backend Analysis](BACKEND_ANALYSIS.md)
- [Deployment Guide](DEPLOYMENT.md)
- [Security & Accessibility Report](SECURITY_ACCESSIBILITY_REPORT.md)
- [Usability Evaluation Report](USABILITY_EVALUATION_REPORT.md)

## License
MIT
