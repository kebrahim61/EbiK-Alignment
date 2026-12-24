# Ebi.K Alignment — hardened release source

This archive contains the app HTML and a GitHub Actions workflow that generates an Android Release APK.

## Privacy and permission design
- The workflow removes all `<uses-permission>` entries from the generated Android manifest.
- Android backup, debugging, and cleartext traffic are disabled in the generated manifest.
- The HTML includes a restrictive Content Security Policy with `connect-src 'none'`.
- Image selection remains user-initiated through the Android file chooser (`input type=file`); the app does not declare camera, photo-library, or storage permissions. If the user declines the optional image or cancels the Android chooser during a report/share/save action, that action continues without an image.
- This is not a security certification. The generated APK still requires device testing, dependency review, and a final manifest/APK inspection.

## Build
Push to `main` or run the workflow manually under Actions. Without signing secrets, the workflow uploads an **unsigned Release APK** which cannot be installed as a normal trusted release until signed.

For a signed release, create and securely retain your own Android upload/release keystore. Add these GitHub Actions repository secrets:
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

Do not commit the keystore or passwords to the repository. Back up the keystore securely; losing it can prevent updates under the same app identity.

The workflow pins Capacitor packages to 6.2.1 and uploads `EbiK-Alignment-Release`.
