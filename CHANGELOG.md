# Changelog

All notable changes to the **Rozio Customer Mobile Application** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-15

### Added
- Complete Flutter consumer & B2B wholesale mobile application architecture.
- Modular feature domain organization under `lib/features/` with 60+ domain modules.
- Real-time auction module with live bidding, outbid notifications, and checkout flow.
- B2B Wholesale module with tiered volume pricing and minimum order quantity support.
- Multi-gateway checkout (Stripe, PayPal, SSLCommerz, Razorpay, Cash on Delivery).
- Firebase Cloud Messaging integration for foreground and background order tracking alerts.
- Live in-app merchant chat supporting image and file attachments.
- Unit test suite for `PriceConverter` and `DateConverter`.
- GitHub Actions CI workflow for static code analysis and automated testing.

### Fixed
- Base URL initialization crash in `DioClient` on non-web platforms.
- Unhandled `Null check operator used on a null value` exceptions across `PriceConverter`.
- `FormatException` on irregular ISO-8601 date parsing in `DateConverter`.
- Memory leaks caused by unmanaged `TextEditingController` and `FocusNode` instances in stateful screens.
