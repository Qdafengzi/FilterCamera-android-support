# FilterCamera Privacy Policy

**Effective date:** December 8, 2026  
**Developer:** Qdafengzi  
**Contact:** [qdafengzi@gmail.com](mailto:qdafengzi@gmail.com)

## 1. Overview

FilterCamera is a local-first camera app. This policy explains how the app accesses, processes, stores and shares information. FilterCamera has no user accounts and does not sell personal information. The app shows ads through Google AdMob (app open ads and optional rewarded video ads); ad-related data processing is described in sections 5 and 6.

## 2. Information accessed or processed

To provide photography, video recording, live filters, beauty effects, portrait segmentation, Dual view and ads, the app may access or process:

- Camera frames, captured photos and videos;
- Microphone audio only while recording video with sound after permission is granted;
- Face positions, contours and subject masks for beauty effects, reshaping, portrait blur and focus feedback;
- The single image you pick with the system photo picker for Dual view, used only on the device to compose photos and videos;
- Filter parameters, camera settings, language and interface preferences, and the expiry time of a rewarded-video unlock;
- A recent system-provided location only after you enable Save location and grant permission. It is written to new photo Exif metadata;
- Device and app information, per-installation identifiers, performance metrics, API configuration, input and output sizes, feature events and error codes that Google ML Kit may collect for diagnostics and usage analytics;
- Device identifiers such as the advertising ID and app set ID, IP address (from which an approximate location can be inferred), device and app information such as model, OS version and language, ad interactions such as impressions, clicks and video views, and crash and performance diagnostics that Google AdMob may collect to serve and measure ads, prevent fraud and abuse, and for analytics.

Photos, video frames, face imagery, contours, segmentation images and the image you choose for Dual view are processed on the device. They are not uploaded to a developer server and are not provided to advertising services.

## 3. Permissions

- **Camera:** preview, photography, video and camera capability detection.
- **Microphone:** video sound; requested when the related feature is used.
- **Photos and videos:** the app does not request permission to read your photo library. The thumbnail shows only media saved by this app, the gallery is opened in the system gallery app, and Dual view uses the system photo picker so that only the image you select is shared with the app.
- **Location:** optionally writes a recent location to a new photo. Save location is off by default and can be turned off or revoked at any time.
- **Internet and network state:** used to load and show ads, obtain ad consent information, and for component delivery, diagnostics and usage analytics by components such as ML Kit; not used to upload your photos or videos to a developer server.
- **Advertising ID:** used by the Google Mobile Ads SDK for ad delivery, frequency capping, measurement and fraud prevention. You can reset or delete your advertising ID in Android settings.
- **Vibration:** shutter feedback.

You may deny optional permissions or withdraw them in Android settings. Features that depend on a denied permission may be unavailable.

## 4. Local processing and storage

Rendering, filters, beauty processing, face detection, subject segmentation, Dual view composition and photo processing primarily run on your device. Photos, videos and optional RAW DNG files are saved to the device media library. Temporary files are kept in app cache and deleted after processing or later removed by Android. Settings, filter preferences and rewarded-unlock state remain in private app storage until you clear app data or uninstall the app. Android backup or device migration may transfer some preferences according to your system and account settings.

## 5. Third-party services and data sharing

**Google ML Kit:** FilterCamera uses Android Jetpack, CameraX and Google ML Kit. Google states that ML Kit diagnostic data is encrypted in transit using HTTPS and is not transferred as data sharing to third parties.

**Google AdMob (advertising):** the app includes the Google Mobile Ads SDK and Google's User Messaging Platform (UMP). The ad-related information listed in section 2 is sent to Google over HTTPS and used by Google for ad delivery, measurement, fraud prevention and analytics. See [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites). The developer does not provide your photos, videos, face data or location to advertising services.

**Rewarded video:** Dual view can be unlocked for 24 hours by watching a rewarded video. The unlock is granted only after the ads SDK confirms the video was completed, and the expiry time is stored only on your device.

Google's processing is governed by the [Google Privacy Policy](https://policies.google.com/privacy). Media you intentionally share through Android is handled by the app or service you select under its policy.

## 6. Ad choices and consent

Users in the European Economic Area, the UK and Switzerland are shown Google's consent form on first use and can choose whether to consent to personalized ads and related data processing. You can change your choice at any time in the app under Settings → Privacy → Ad privacy settings. If you do not consent to personalized ads, non-personalized or limited ads may still be shown, which still use a small amount of data for fraud prevention and frequency capping.

Users in all regions can delete or reset the advertising ID, or turn off ad personalization, in Android settings.

## 7. Retention and deletion

The developer does not operate user accounts or store your photos, videos or location on a developer server. Delete captured media from your device, clear cache or app data in Android settings, or uninstall the app to remove private local data. Google controls retention of ML Kit diagnostic data and ad-related data under its policies. Support information you voluntarily email is used to respond and troubleshoot, then deleted when no longer needed.

## 8. Security, children and changes

The app uses Android permissions, private app storage and system media storage. Data sent by third-party SDKs is transmitted using HTTPS. FilterCamera is not designed for children under 13, and the developer does not knowingly collect children's personal information. This policy may be updated when features or data practices change, and the effective date will be revised.

## 9. Contact

For privacy questions, feedback or deletion requests, contact [qdafengzi@gmail.com](mailto:qdafengzi@gmail.com).
