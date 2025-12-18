# Warung Flutter (Demo)

Demo Flutter app for a small restaurant/warung. Contains:

- Menu list (with categories)
- Add to cart, update quantity
- Checkout with mock payment stub (cash/gateway stub)
- QR scanner to read table number (uses `mobile_scanner`)
- Customer data form (name, phone, address)
- State management using `provider`
- Mock API reading `assets/menu.json`

How to run

1. Ensure Flutter is installed and environment is set up.
2. From project root, get dependencies:

```bash
flutter pub get
```

3. Run on an emulator or device:

```bash
flutter run
```

Notes on payment integration

- `lib/services/payment_service.dart` is a stub. Replace methods with real SDK calls for Stripe/Midtrans.
- Insert credentials in your secure location (not in code). This README indicates where to look:
  - payment stub is `lib/services/payment_service.dart` — adapt to your gateway.

QR scanning

- The app uses `mobile_scanner` which requires camera permissions. Grant these when prompted.

Files of interest

- `lib/services/mock_api.dart` — mock API using `assets/menu.json`.
- `lib/providers/*` — cart & user state.
- `lib/screens/*` — UI screens.

This is a demo; do not use the payment stub for production.
# cafesync_application_1

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
