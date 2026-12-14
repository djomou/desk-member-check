# desk-member-check

![Android 7+](https://img.shields.io/badge/Android-7.0%2B-3DDC84) ![on-device](https://img.shields.io/badge/inference-on--device-orange)

## What's new

**0.1.0** — first cut

- One reference photo against one live capture
- Liveness is checked before the match
- Clear reason when it fails
- No gallery, no database

**Unreleased** — planned

- Show the reason as a coloured chip instead of plain text
- Optional second attempt before failing
- Export the last result as JSON
- Compare against the front-camera preview instead of a still

## About

Compares a live capture with one reference photo for the member and says pass or fail, with the reason. A wall tablet at the entrance identifies members and sends an unlock signal to the door controller.

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).

## Getting started

- **SDK:** `app/libs/` needs the FaceOnLive aar; it comes from https://github.com/FaceOnLive/Face-Recognition-SDK-Android.
- **Licence:** You need a licence key. The machine code comes from `FaceSdk.machineCode(context)`; put the key you get back in `local.properties` as `face.license`.
- **Build:** Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync.
- **Device:** Deploy to a phone, not an emulator.
- **Try it:** Pick a reference photo and a live photo; the result shows up under the buttons.

## Links

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
