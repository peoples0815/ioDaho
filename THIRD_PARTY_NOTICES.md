# Third-party notices / Drittanbieterhinweise

ioDaho-owned source: GPL-3.0-only, with the additional permission in LICENSE-EXCEPTION.
Third-party components retain their own licenses and copyright notices.

The Android application uses:
- Google Play services Location (21.3.0) and its client dependencies: Google's applicable SDK terms; included third-party texts are provided by the SDK packages.
  https://developers.google.com/android/guides/overview/
  https://developers.google.com/android/guides/opensource
- ZXing Android Embedded (4.3.0), JourneyApps / ZXing authors: Apache-2.0.
  https://github.com/journeyapps/zxing-android-embedded
- ZXing core: Apache-2.0. https://github.com/zxing/zxing
- Kotlin and its standard library: Apache-2.0, with component-specific notices.
  https://github.com/JetBrains/kotlin
- AndroidX dependencies: see their individual license and notice files.
  https://developer.android.com/jetpack/androidx

The test dependencies JUnit 4 and org.json are not shipped in the APK.
At build time, license and notice files packaged in resolved runtime AAR/JAR
dependencies are copied into APK assets. The ioDaho license menu makes these
available offline, in addition to the project license.

This overview does not replace the original license texts or copyright notices.
