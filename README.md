# PoshanScan: food barcode health scanner for India

Scan a packaged food, get a 0–100 health score made for you, and see how much you can safely eat.

## Get the APK on your phone (no Android Studio needed)

1. Sign in at github.com (a free account is enough) and click **New repository**. Name it `PoshanScan`, choose **Private**, then click **Create**.
2. On the new repo page, click **uploading an existing file**. Unzip this project and drag **everything inside the `PoshanScan` folder** into the page, including the hidden `.github` folder. On a Mac, press Cmd+Shift+. in Finder to show hidden folders. Then click **Commit changes**.
3. Open the **Actions** tab. A "Build APK" run starts automatically and takes about 5–8 minutes.
4. When it shows a green tick, open the run, scroll to **Artifacts** and download **PoshanScan-apk**. Unzip it to get `PoshanScan.apk`.
5. Send the APK to your phone (Google Drive, email or WhatsApp to yourself) and tap it. If Android asks, allow "Install unknown apps" for that app.

Future updates install over the old version, because every build uses the same signing key (`app/poshanscan.keystore`).

**Alternative:** open the folder in Android Studio, then choose **Build → Build APK(s)**.

## Connect your Ultrahuman Ring or watch
1. In the Ultrahuman app (or Samsung Health, Fitbit, Google Fit and so on), turn on **Health Connect** sync.
2. In PoshanScan, go to Home → **Connect health data** and choose what to share.
On Android 13 and below, install "Health Connect" from the Play Store first. The app prompts you.

## How the scoring works
- **Base score:** the Nutri-Score method (energy, sugar, saturated fat and sodium against protein, fibre and fruit/veg), mapped to 0–100.
- **Personal score:** adjusted for your goal (blood sugar, heart/BP, weight loss, muscle gain), your age, ultra-processing (NOVA 4), additives and trans fat.
- **Daily limits:** Mifflin–St Jeor calories with ICMR-NIN 2024 and WHO limits for sugar, salt, saturated fat and fibre. They're raised when Health Connect shows extra activity.
- **"How much":** the amount at which this one food uses a set share of your daily calorie, sugar, salt and saturated-fat budget. Healthier foods get a bigger share. The amount also shrinks if you've already logged food today.

## Privacy
All data stays on the phone in encrypted storage. Health data is read-only. The only network call sends the barcode to Open Food Facts. App data is excluded from cloud backup.

This app gives general guidance and is not medical advice.
