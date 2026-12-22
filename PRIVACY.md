# Privacy Policy — Lappaa

**Last updated: December 2026**

---

## The Short Version

Lappaa does not collect, upload, or share your data. Your voice and video recordings, transcriptions, and exported videos stay on your device unless you share them. There is no Lappaa account, no backend server, and no cloud processing by us.

---

## On-Device Processing — What This Actually Means

Recording, transcription, caption translation, noise reduction, audio mastering, and video rendering run on your iPhone, iPad or Mac.

This is an architectural decision, not a policy promise. There is no server to receive your audio because there is no server.

The network is used for purchases through the App Store, the downloads described below, links you open, and, on iOS 27 and iPadOS 27, images you ask Apple to make.

---

## Permissions

### Microphone and Camera
Used to record audio/video when you start a recording session. The media is stored locally on your device and is never transmitted. You control when recording starts and stops.

### Speech Recognition
Used to generate captions and transcripts on-device via Apple's framework.

Note: Apple's frameworks may have their own data handling at the OS level. See [Apple's Privacy Policy](https://www.apple.com/legal/privacy/) for details.

### Photo Library — Add Only
Used to save your exported videos to the Photos app. "Add Only" access means Lappaa cannot read or browse your existing photos.

To bring in a photo or a video, you choose it in Apple's photo picker. Lappaa gets only the files you choose, so it doesn't ask for access to your library.

### Notifications
Optional. Used to show the recording status on your Lock Screen and Dynamic Island, and to tell you when an export is ready. No content is delivered from a remote server.

---

## Image Generation

Lappaa makes images only when you ask, with Apple's Image Playground. On iOS 26 and iPadOS 26 this happens on your device. On iOS 27 and iPadOS 27 Apple makes the images on its Private Cloud Compute, so your prompt is sent to Apple. This is off until you turn it on in Lappaa's **Settings › Image Generation**. We receive neither the prompt nor the image. See [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## Downloads You Choose

Lappaa can download an optional speech recognition model. The file comes from Hugging Face, which sees your IP address, as any website does. Your recordings are not sent: the model runs on your device.

iOS may also download language files from Apple for speech recognition and translation.

---

## Crash Reports

After a crash or a long hang, iOS can give Lappaa a technical report. It is kept on your device, in Lappaa's **Settings › Diagnostics**. Nothing is sent automatically: you can share a report with the developer, or delete it.

If you have chosen to share analytics with app developers in the iOS Settings, Apple may also pass crash reports and usage statistics on to us, as for any app. See [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## Purchases & Subscriptions

Lappaa Pro subscriptions and the Lifetime purchase are handled entirely by Apple via the App Store. Lappaa does not process payments and does not have access to your payment information. See [Apple's Media Services Terms](https://www.apple.com/legal/internet-services/itunes/).

---

## Data Stored on Your Device

Lappaa stores locally:
- Audio and video recordings and imported media files
- Draft projects (trim points, text, layout, visualizer settings)
- Exported video files
- App settings and preferences
- Crash reports from iOS

This data is protected by your device's encryption when the device is locked. Lappaa does not use iCloud sync. A backup file is made only when you ask, and goes where you choose to save it.

---

## Cleanup

To manage local storage, Lappaa removes older versions of a recording by rules you can change in Settings. It never removes a recording, or its last version, by itself.

- **Active versions** — after 7 days without changes, or when the recording has five newer ones
- **Exported versions** — after 30 days
- **Archived versions** — never

Recordings you delete wait in Recently Deleted for 30 days, or as long as you choose.

---

## GDPR

Lappaa is developed in Europe and built with GDPR compliance as a structural default. Because no personal data is processed externally, there is no data controller relationship in the conventional sense. Your rights — access, portability, deletion — are exercised entirely on your own device. Deleting the app removes all data.

---

## Children

Lappaa does not collect personal data from anyone, children included.

---

## Changes

If this policy changes in a meaningful way, the date above will be updated. Given the local-only architecture, significant changes to data handling are unlikely.

---

## Contact

Questions? Visit the [Support page](SUPPORT.md) or write to support at lappaa.com.

---

*Lappaa is made in Europe by an independent developer committed to building tools that respect your data as much as your creativity.*
