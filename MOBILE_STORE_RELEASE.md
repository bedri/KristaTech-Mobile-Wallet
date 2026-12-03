# KRISTA Mobile Wallet — App Store, Google Play & PWA Release Checklist

> Last Updated: 2026-12-03  
> Package ID: `org.kristatech.wallet` · Version: `0.1.0`

---

## 1. Web / Mobile PWA Hosting Release

1. Build static output:
   ```bash
   npm run assets && npm run typecheck && npm run generate
   ```
2. Serve `.output/public/` over **HTTPS** with these required headers:
   - `/manifest.webmanifest` -> `Content-Type: application/manifest+json; charset=utf-8`
   - `/sw.js` -> `Cache-Control: no-cache`
3. Verify icons (`192x192`, `512x512`, `maskable 512x512`, `180x180` Apple Touch Icon) and `/manifest.webmanifest` `"id": "/"`.

---

## 2. Google Play (Android / Capacitor 6)

### Prerequisites on Build Workstation
- Android SDK **API 35** (`compileSdkVersion = 35`, `targetSdkVersion = 35`, AGP `8.7.2`, Gradle `8.9`) + JDK 17+ (`JAVA_HOME` configured) + Android Studio / Gradle.
- Run asset generation and Capacitor Android sync:
  ```bash
  npm run assets
  npm run typecheck
  npm run cap:prepare
  ```
- Verified in [`android/app/src/main/AndroidManifest.xml`](android/app/src/main/AndroidManifest.xml):
  - `android.permission.CAMERA` (for live QR scanning)
  - `<intent-filter>` handling `krista://` and `kristatech://` payment links (`ACTION_VIEW` + `BROWSABLE`)
  - Adaptive & legacy mipmaps in `android/app/src/main/res/mipmap-*`

### Release Bundle (.aab)
1. Copy [`android/keystore.properties.example`](android/keystore.properties.example) to `android/keystore.properties` (git-ignored) and fill in your release keystore path & credentials — or set environment variables `KRISTA_KEYSTORE_FILE`, `KRISTA_KEYSTORE_PASSWORD`, `KRISTA_KEY_ALIAS`, `KRISTA_KEY_PASSWORD`.
2. Build signed App Bundle:
   ```bash
   cd android && ./gradlew bundleRelease
   ```
3. Google Play Data Safety & Review Declarations:
   - **Wallet Model:** Strictly non-custodial. Seed phrases, WIF private keys, and AES-GCM encrypted vaults never leave the user's device.
   - **Camera Rationale:** Used exclusively for scanning payment request QR codes and paper backup QR codes; zero photos stored or transmitted.
   - **Data Collection:** No telemetry, analytics SDKs, or cloud key escrow.

---

## 3. Apple App Store (iOS / Capacitor 6)

### Prerequisites on macOS Build Machine
- Xcode 15+ and CocoaPods (`pod install`).
- Sync static assets & plist permissions from this repository:
  ```bash
  npm run generate
  npm run cap:configure
  npm run cap:copy:ios
  npx cap sync ios
  ```
- Verified in [`ios/App/App/Info.plist`](ios/App/App/Info.plist):
  - `NSCameraUsageDescription`: Clear explanation for KRISTA QR code scanning.
  - `CFBundleURLTypes`: Registers `krista` and `kristatech` URL schemes under `org.kristatech.wallet`.
  - AppIcon `1024x1024` in `ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png`.

### App Store Connect Notes
- Set Apple Developer Signing Team in `ios/App/App.xcodeproj` (`DEVELOPMENT_TEAM`) or pass `xcodebuild -workspace ios/App/App.xcworkspace -scheme App DEVELOPMENT_TEAM=<TEAM_ID> archive`.
- **Export Compliance:** Declared in `ios/App/App/Info.plist` with `<key>ITSAppUsesNonExemptEncryption</key><false/>` (standard OS TLS and local WebCrypto AES-GCM/PBKDF2 only).
- **Optional Future Enhancement:** Biometric FaceID/TouchID wrapper (`@aparajita/capacitor-biometric-auth`) can unlock the encrypted Quick PIN envelope without changing core vault cryptography.

---

## 4. Public Privacy Policy Requirement

Before submitting to Google Play or Apple App Store, ensure the public privacy policy page is live at:
- `https://kristalteknoloji.com/privacy`
