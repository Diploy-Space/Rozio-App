# Rozio — Enterprise Multi-Vendor eCommerce & Wholesale Consumer App

[![Flutter](https://img.shields.io/badge/Flutter-3.24%2B-02569B?logo=flutter)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.5%2B-0175C2?logo=dart)](https://dart.dev)
[![Android](https://img.shields.io/badge/Android-5.0%2B%20(API%2021%2B)-3DDC84?logo=android)](https://developer.android.com)
[![iOS](https://img.shields.io/badge/iOS-12.0%2B-000000?logo=apple)](https://developer.apple.com/ios/)
[![License](https://img.shields.io/badge/License-Proprietary-blue.svg)](#license)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen.svg)](#)
[![Tests](https://img.shields.io/badge/Tests-Passing-success.svg)](#)

A high-performance, enterprise-grade Flutter consumer application for retail multi-vendor e-commerce, B2B wholesale ordering, real-time auction bidding, multi-currency checkout, and direct merchant messaging.

---

## 📑 Table of Contents
1. [Key Features](#-key-features)
2. [Tech Stack & Architecture](#-tech-stack--architecture)
3. [Directory Structure](#-directory-structure)
4. [Prerequisites](#-prerequisites)
5. [Getting Started](#-getting-started)
6. [Testing & Quality Assurance](#-testing--quality-assurance)
7. [Building for Production](#-building-for-production)
8. [CI/CD & Workflows](#-cicd--workflows)
9. [Contributing & Security](#-contributing--security)
10. [License](#-license)

---

## ✨ Key Features

### 🛍️ Retail & Marketplace
- **Dynamic Catalog & Filtering:** Search suggestions, multi-level category navigation, brand browsing, and advanced price/rating filters.
- **Flash Deals & Featured Products:** Time-limited promotional counters, clearance sale sections, and deal-of-the-day showcases.
- **Interactive Product Details:** Multi-variation selectors (size, color, attributes), customer review breakdowns, and related product recommendations.
- **Cart & Wishlist Synchronization:** Offline-resilient local persistence seamlessly synced with server carts upon authentication.

### 🏢 B2B Wholesale Module
- **Tiered Volume Pricing:** Automatic price deductions based on order quantities.
- **Minimum Order Quantity (MOQ):** Wholesale purchase constraints and shop-specific wholesale vouchers.
- **Dedicated Wholesale Checkout:** Streamlined B2B order placement with company billing support.

### 🔨 Real-Time Auction & Bidding
- **Live Bid Submission:** Real-time auction listings with countdown timers and automated minimum increment validation.
- **Bid History & Notifications:** Instant outbid alerts via push notifications and live status updates.
- **Escrow-Backed Checkout:** Direct winner checkout upon auction conclusion.

### 💳 Payments & Checkout
- **Multi-Gateway Support:** Digital payments via Stripe, PayPal, Razorpay, SSLCommerz, Flutterwave, Paystack, and Cash on Delivery (COD).
- **Multi-Currency Engine:** Real-time exchange rate calculations with custom symbol positioning.
- **Wallet & Loyalty Points:** Integrated user balance, bonus claims, and loyalty point conversion.

### 💬 Communication & Tracking
- **Direct Merchant Chat:** In-app real-time messaging with individual shop owners and delivery personnel.
- **Live Order Tracking:** Step-by-step dispatch milestones (Pending, Processing, Out for Delivery, Delivered).
- **Firebase Push Notifications:** Rich interactive background and foreground push notifications.

---

## 🛠 Tech Stack & Architecture

- **Framework:** Flutter (3.24.0+ / 3.47+)
- **Language:** Dart (3.5.0+ / 3.13+)
- **Architecture:** Clean Architecture with Feature-First Domain-Driven Design (DDD)
- **State Management:** `Provider` (`ChangeNotifier`)
- **Navigation:** `GoRouter` declarative routing
- **Service Locator / DI:** `GetIt` (`sl`)
- **Networking:** `Dio` client with logging interceptors, automatic error handling, and token management
- **Local Storage:** `Drift` (SQLite) relational cache & `shared_preferences`
- **Internationalization:** Multi-language catalog support with RTL/LTR layout flipping

---

## 📂 Directory Structure

```
Rozio-App/
├── android/                    # Native Android project configuration (Gradle Kotlin DSL)
├── assets/                     # Fonts, images, brand icons, and language JSON files
├── ios/                        # Native iOS configuration (Xcode workspace & Podfile)
├── lib/
│   ├── common/                 # Reusable widgets, loaders, buttons, dialogs, enums
│   ├── data/                   # Remote data sources, DioClient, error handler
│   ├── features/               # 60+ modular feature domains
│   │   ├── address/            # Delivery & billing address management
│   │   ├── auction/            # Auction listings, detail, bidding, and claim
│   │   ├── auth/               # Login, registration, OTP verification, social auth
│   │   ├── cart/               # Shopping cart & local cache syncing
│   │   ├── chat/               # Live chat with vendors & delivery drivers
│   │   ├── checkout/           # Multi-gateway payments & shipping methods
│   │   ├── home/               # Dynamic home feed, banners, deals, top stores
│   │   ├── order/              # Order history, reordering, and live tracking
│   │   ├── product/            # Product cards, reviews, variations, restock
│   │   ├── profile/            # User profile, password management, account deletion
│   │   ├── wallet/             # Digital wallet, top-up, and transaction log
│   │   └── wholesale/          # Wholesale catalog, tiered pricing, and vouchers
│   ├── helper/                 # Null-safe PriceConverter, DateConverter, API helpers
│   ├── localization/           # Localization controllers & language models
│   ├── push_notification/      # FCM background & foreground notification handler
│   ├── theme/                  # Light & Dark theme definitions and palettes
│   ├── utill/                  # Dimensions, styles, color resources, and constants
│   ├── di_container.dart       # Dependency injection container (GetIt)
│   └── main.dart               # Application entrypoint & initialization
└── test/
    ├── unit_test.dart          # Unit test suites (PriceConverter, DateConverter)
    └── widget_test.dart        # Application smoke & sanity tests
```

---

## 📋 Prerequisites

Before running or building the application, ensure your environment has:
- **Flutter SDK:** `>=3.24.0` (Recommended: `3.47.x`)
- **Dart SDK:** `>=3.5.0`
- **JDK:** OpenJDK 17
- **Android Studio / Xcode:** Latest versions with Android SDK Tools and CocoaPods (`>=1.14.0`)

---

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Diploy-Space/Rozio-App.git
cd Rozio-App
```

### 2. Configure Backend Endpoint
Open `lib/utill/app_constants.dart` and set your API base URL:
```dart
static const String baseUrl = 'https://your-api-domain.com';
static const String appName = 'Rozio';
```

### 3. Install Dependencies
```bash
flutter pub get
```

### 4. Code Generation
If modifying Drift database schemas or models:
```bash
dart run build_runner build --delete-conflicting-outputs
```

### 5. Run the App
```bash
# Debug mode on connected device / emulator
flutter run

# Release mode
flutter run --release
```

---

## 🧪 Testing & Quality Assurance

The codebase enforces strict static analysis standards and automated unit test suites.

```bash
# Run static analysis
dart analyze .

# Execute unit and widget tests
flutter test
```

---

## 📦 Building for Production

### Android

```bash
# Build standalone Release APK
flutter build apk --release

# Build Google Play Store App Bundle (.aab)
flutter build appbundle --release
```
The output will be generated at `build/app/outputs/flutter-apk/app-release.apk` or `build/app/outputs/bundle/release/app-release.aab`.

### iOS

```bash
# Install CocoaPods dependencies
cd ios && pod install && cd ..

# Build iOS archive (.ipa)
flutter build ipa --release
```

---

## 🔄 CI/CD & Workflows

Automated GitHub Actions workflow (`.github/workflows/ci.yml`) runs on all pushes and pull requests to `main` and `develop` branches:
- Dependency resolution (`flutter pub get`)
- Code analysis (`dart analyze`)
- Automated testing (`flutter test`)

---

## 🤝 Contributing & Security

- Read our [Contributing Guidelines](CONTRIBUTING.md) before submitting a pull request.
- Follow our [Code of Conduct](CODE_OF_CONDUCT.md).
- To report security vulnerabilities, review our [Security Policy](SECURITY.md).

---

## 📄 License

This software is maintained and distributed by the **Rozio Engineering Team** under [Diploy-Space](https://github.com/Diploy-Space). All rights reserved.
