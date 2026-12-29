# Corresponding source / Quellcode

The complete ioDaho application source, resources and Gradle configuration
are included in the version-specific ioDaho-Android archive. The GitHub
repository tag matching each official APK release contains that archive and the
GitHub Actions build workflow (.github/workflows/build-apk.yml).

Build with JDK 17, Gradle 8.11.1, Android SDK platform 36 and build-tools 35.0.0:
extract the Android archive, enter its root and run
`gradle --no-daemon testDebugUnitTest assembleRelease`.
The SDK and third-party libraries are obtained from the declared repositories.
An alternative installation can be built and signed with your own Android key.
The official signing key is not part of this source distribution.

https://github.com/peoples0815/ioDaho
