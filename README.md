# Harashim Rain Monitor (Android Studio project)

This is an Android source project for a home-screen precipitation widget using the Israel Meteorological Service (IMS) observations API.

## Before using
1. Request an IMS API token. Sign the terms-of-use form on https://ims.gov.il/en/ObservationDataAPI and email it to ims@ims.gov.il.
2. Open this project in Android Studio (Hedgehog or newer), allow Gradle sync, then build and install the `app` configuration.
3. Open Harashim Rain Monitor and paste the token. The app encrypts it with Android Keystore.
4. Add the widget: long-press the Android home screen → Widgets → Harashim Rain Monitor.

## Data/API notes
- API authorization header: `Authorization: ApiToken YOUR_TOKEN`.
- The app requests IMS station metadata, looks for Harashim/חרשים, discovers a channel whose name contains Rain/Precipitation, then requests that channel's daily data.
- IMS API documentation: https://ims.gov.il/en/ObservationDataAPI
- The current implementation is an initial integration scaffold. IMS metadata/JSON field naming can vary; if the first connection reports that the station, channel, or value could not be found, inspect the actual IMS response and adjust the matching/parser in `RainSync.kt`. Do not treat a missing value as zero rainfall.
- The displayed daily amount is currently the latest numeric rain value found in the daily channel response, not guaranteed to be a day-total accumulator until verified against the Harashim channel's documented semantics.
- Android may delay background work due to Doze, battery saver, or manufacturer restrictions. WorkManager's 15-minute interval is a minimum scheduling interval, not an exact clock.

## Build
Requires Android Studio and JDK 17. Open the folder containing `settings.gradle.kts` and build the APK from Build > Build Bundle(s) / APK(s) > Build APK(s).

## Security
The token is encrypted locally using an AES-GCM key held in Android Keystore. It is only added to the HTTPS Authorization header for calls to api.ims.gov.il. Never commit or share your token.
