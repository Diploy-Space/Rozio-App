# Contributing to Rozio App

Thank you for investing your time in contributing to the Rozio Customer Mobile Application!

## Code of Conduct
This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## Development Workflow
1. Fork the repo and create your branch from `develop`:
   ```bash
   git checkout -b feature/amazing-feature
   ```
2. Ensure you have installed the required Flutter SDK (`>=3.24.0`).
3. Run `flutter pub get` to install dependencies.
4. Implement your feature or bug fix.
5. Verify code quality:
   ```bash
   dart analyze .
   flutter test
   ```
6. Commit your changes with descriptive messages following [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(cart): add bulk quantity selector`
   - `fix(checkout): resolve price calculation null check`
   - `docs(readme): update setup prerequisites`
7. Push to your branch and submit a Pull Request targeting `develop`.
