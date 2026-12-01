# Dino VPN â loginUser

A **Flutter VPN client** (V2Ray) with account login, published as version **1.5.0**. Sign in with your email and password, receive an access token from the service API, and keep the session securely on the device.

> â ï¸ **Note:** this repository currently contains the **login flow only**. `lib/main.dart` references `pages/Splash.dart` and `pages/home.dart`, which are not included in the repository, so the app cannot build as-is.

## Key Features (in this repository)

- ð **Email/password login** against the ArchNet API (Dio) with field validation and error handling
- ð¾ **Secure session storage** with `flutter_secure_storage`
- ð®ð· RTL Persian UI with the Vazir font

## Technologies

- **Flutter / Dart**
- **get** â state management and routing
- **dio** â HTTP client
- **flutter_secure_storage** â credential storage
- **firebase_analytics / firebase_core** â analytics
- **qr_flutter** â QR rendering
- **device_info_plus, dart_ipify** â device and network info

## Getting Started

```bash
git clone https://github.com/Melika2082/loginUser.git
cd loginUser
flutter pub get
flutter run
```

*(See the note above about the pages that are not yet included in the repository.)*

## Project Structure

```
lib/
âââ api/
â   âââ api_service.dart       # Login API service
âââ model/
â   âââ login_model.dart       # Request/response models
âââ pages/
â   âââ login.dart             # Login screen
âââ main.dart
```
