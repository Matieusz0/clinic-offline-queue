# Clinic front desk: offline queue and sync

Works with no signal at the front desk and syncs decision results to your server whenever a connection appears.

Usable as a starting point; not hardened for production.

## Recipes

### 1. Run it

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Deploy to a phone, not an emulator.
- [ ] Identify a photo with airplane mode on, then turn it off and watch the queue drain.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.82 and liveness is 0.55. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own patient flow

Reception captures a patient's face and the record opens on a match instead of a name search. Change the strings and the decision callback; the engine calls stay the same. Masks and bandages happen in clinics. Keep a manual lookup path, and do not treat a failed match as a reason to turn someone away.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Built on the on-device FaceOnLive SDK ([Android SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness SDK](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)). Nothing is uploaded for the check itself.
