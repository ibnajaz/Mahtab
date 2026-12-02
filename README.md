# Mahtab Android package (Capacitor)

`www/index.html` is the whole app. `www/privacy-policy.html` is the policy to host online.

## Build (on a computer with Node 18+, Android Studio, JDK 17)
1. `cd mahtab-android && npm install`
2. `npx cap add android`
3. Put a 1024x1024 `resources/icon.png` (and `resources/splash.png`, 2732x2732) then `npx @capacitor/assets generate --android`
4. `npx cap sync android`
5. In `android/app/src/main/AndroidManifest.xml` add inside `<manifest>`:
   `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>` and `ACCESS_COARSE_LOCATION`
6. `npx cap open android`, then Build > Generate Signed Bundle (AAB). Create the upload keystore and BACK IT UP.
7. Test on a real phone, with airplane mode and with GPS permission denied.

## Before upload
- Package name `com.abdulahad.mahtab` is permanent once published. Change it in capacitor.config.json first if you want another.
- Host the privacy policy and paste the URL in Play Console.
- Enrol in Play App Signing. Fill Data safety and content rating (see store/listing.md).
- Check Google's current rules for new personal developer accounts (closed testing requirement) and the current target API level.
- Hardware back button: the app already uses browser history; add `@capacitor/app` listener later if the back button exits too early.
