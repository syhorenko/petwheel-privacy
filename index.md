# PetWheel — Privacy Policy

*Last updated: June 3, 2026*

---

## What data this app collects

### Data that stays on your device

PetWheel stores the following information **locally on your iPhone only**. It is never transmitted to any server controlled by us:

- Pet profiles (name, type, photo, birthday, notes)
- Running wheel session history (date, duration, distance, rotation count)
- App settings (wheel diameter, distance units, accent color, app lock preference)

---

### Analytics data — collected by Firebase Analytics

PetWheel uses **Google Firebase Analytics** to understand how the app is used in aggregate. Firebase automatically collects:

- App events (e.g. a wheel was connected, a session was recorded, a setting was changed)
- Screen navigation
- Device type, iOS version, and app version
- A Firebase-generated device identifier

This data is **not linked to your name, email, or any personal identity**. No pet names, photos, or activity details are sent to Firebase.

Google's privacy policy: [policies.google.com/privacy](https://policies.google.com/privacy)

---

### Crash reports — collected by Firebase Crashlytics

PetWheel uses **Google Firebase Crashlytics** to receive reports when the app crashes or encounters an error. Crashlytics collects:

- Stack traces and error context at the time of the crash
- Device state (iOS version, device model, free storage)
- A Crashlytics installation UUID

Crash reports do **not** contain pet data or Bluetooth data. The data is used solely to diagnose and fix bugs.

---

## Device permissions

| Permission | Why it's used |
|---|---|
| **Bluetooth** | To connect to your ESP32 running wheel sensor and sync sessions |
| **Camera** | To measure your wheel's diameter using your camera (optional) |
| **Face ID / Passcode** | To lock the app if you enable that setting (optional). Biometric data never leaves your device and is managed entirely by iOS |

---

## Third parties

PetWheel does not sell data to any third party. The only third-party services used are Google Firebase Analytics and Firebase Crashlytics, described above.

---

## Children

PetWheel is not directed at children under 13 and does not knowingly collect data from them.

---

## Changes to this policy

If we update this policy, the new version will be posted at this URL with an updated date. Continued use of the app after changes constitutes acceptance.

---

## Contact

Questions? Reach out at: serhii.horenko@gmail.com

---

## App Store Privacy Nutrition Label

Based on this policy, select the following in App Store Connect → App Privacy:

**Analytics Data** → *Data Not Linked to You*
- Identifiers (Firebase device ID)
- Usage Data (screen views, feature events)
- Diagnostics (crash logs)

Everything else: **Not Collected**
