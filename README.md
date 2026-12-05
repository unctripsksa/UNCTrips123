# UNC Trips - Android app

Native Android app (Kotlin) for UNC Trips - Unlimited Communication.
Shows your logo, your 9 services, a booking form (sent to you by WhatsApp or email) and contact buttons.

## 1. Contact details
Already set in `app/src/main/java/com/unctrips/app/Config.kt`:
WhatsApp/phone +966 53 453 3319 and contact@unctrips.com. Booking requests go there.

## 2. Get the APK (no Android Studio needed)
1. Create a free account at github.com and make a new private repository.
2. Upload all files from this folder (keep the folder structure, including `.github`).
3. Open the **Actions** tab -> "Build UNC Trips app" -> wait about 5 minutes.
4. Download **UNC-Trips-debug-apk** from the finished run. Unzip it: this is your `.apk`.
   Anyone can install it by opening the file on their Android phone.

Alternative: install Android Studio, open this folder, press Build -> Build APK(s).

## 3. Publish on Google Play (so anyone can download it)
1. Create a Google Play Console developer account (one-time USD 25 fee, ID verification needed).
2. Create a signing key once and keep it safe forever:
   `keytool -genkey -v -keystore unc-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias unc`
3. In GitHub: Settings -> Secrets and variables -> Actions, add:
   `UNC_KEYSTORE_BASE64` (output of `base64 -w0 unc-release.jks`), `UNC_KEYSTORE_PASSWORD`,
   `UNC_KEY_ALIAS` (unc), `UNC_KEY_PASSWORD`.
4. Re-run the workflow. It now also produces **UNC-Trips-release** with a signed `.aab` file.
5. In Play Console: Create app -> upload the `.aab` -> fill store listing using the images in
   `store-assets/` (512 px icon, 1024x500 feature graphic) -> add a privacy policy URL
   (host one on unctrips.com) -> complete Data safety + content rating -> submit for review.

Package name: `com.unctrips.app` (change in `app/build.gradle.kts` before first upload if you want another).
