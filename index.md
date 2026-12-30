---
layout: default
title: "Privacy Policy"
---

# Privacy Policy for AIO

**Publisher:** AppForge  
**App:** AIO (`com.appforge.aio`) — Android & iOS  
**Contact:** appforge91@gmail.com  
**Last updated:** 30 December 2026

## 1. Summary

AIO is a local-first personal organizer. Your notes and media are stored on your device.

If you turn on backup, encrypted copies go to your Google Drive app-data folder.

AIO may send limited onboarding analytics to Meta (Facebook App Events). Optional AIO Premium uses Google Play Billing via RevenueCat. Reminders use Firebase Cloud Messaging.

AIO also stores the latest count of notes and items in each category, your first onboarding picks, and whether you have AIO Premium (and if so, whether the plan is monthly, quarterly, or yearly) on your Firebase user record. Those counts are exact numbers. Only the latest value is kept. Note titles, note text, amounts, contacts, files, and note IDs are not included in that record.

We do not show display ads. We do not sell your personal data. We do not include a crash-reporting SDK (such as Crashlytics or Sentry) or Firebase Analytics. Optional feedback is sent only if you email us.

## 2. Data Stored on Your Device

Depending on what you create, AIO may store:

- Text notes, expenses, book reviews, and similar content you enter.
- Photos (product dates, business cards, book reviews) and voice recordings.
- Documents you import or share in (office files, text files, and images stored under Documents), plus any optional short note on each file. Videos, archives, `.exe`, and `.dmg` are not accepted into Documents.
- Business-card details you scan or type (name, company, phones, email, website, address, OCR text) — including details about other people.
- Links you save, plus preview title/description/image fetched for those links.
- Subscription **reminder** titles/dates and manually entered reminder names (not your phone’s address book). These reminder notes are separate from optional **AIO Premium** (paid app subscription).
- Content you share into AIO from other apps (text, links, audio, and allowed document or image files). Shared audio still goes to Voice Memos; allowed images and documents go to Documents when that category is available.
- App preferences and backup status (including your Google account email if you enable backup).
- On Android, a Meta anonymous identifier used for App Events.
- When Premium / monetization is active on Android: a RevenueCat anonymous app user ID (and related entitlement state).
- A Firebase anonymous user ID, FCM device token, timezone, app flavor/platform metadata, and schedule timing metadata (note/item IDs, rules, next fire times — not reminder title or body text).
- The latest per-category note counts and item counts, the first onboarding answers saved on the device (picked categories, starter category, and whether onboarding was finished or skipped), and whether AIO Premium is active plus the plan type (monthly, quarterly, or yearly) when a plan can be read. The counts and onboarding answers stay on the device until they are sent, as described in §8.

We do not access your device contacts list or your location sensors.

## 3. Optional Google Sign-In & Drive Backup

Backup is optional. If you sign in with Google, AIO requests access to Google Drive app data only.

Notes and media are encrypted on your device with Argon2id key derivation and AES-256-GCM before upload.

AppForge cannot read your encrypted backup contents. Google cannot read the encrypted note contents either, but Google still processes your Google account identity and stores the encrypted files (and vault setup parameters such as salt in a plaintext vault metadata file) under your account, subject to Google’s policies.

Your Google account email may be stored locally on the device for backup status.

When monetization is enabled, backup may require AIO Premium.

You are responsible for keeping your passphrase and recovery key safe. Losing both means the backup cannot be recovered.

## 4. Permissions

- **Camera / photos** — product dates, business cards, book reviews.
- **Microphone** — voice notes.
- **Notifications / alarms** — reminders. Google Firebase Cloud Messaging is used to wake the app and show reminders. Reminder text may appear on your lock screen and can include names or titles you entered.
- **Internet** — backup, link previews, store billing, analytics/attribution SDKs, remote reminder delivery, and category usage counts.
- **Android advertising ID** — may be collected by Meta and/or RevenueCat for measurement and attribution. AIO does not use it to show display ads.

You can deny or revoke permissions in system settings; related features will not work.

## 5. Meta App Events (Android)

On Android, AIO initializes Meta’s App Events SDK at launch.

Events we log are limited to onboarding funnel steps (for example step name, selected category types, starter choice, and completion). Parameters use short enum-style names. We do not send note titles, note bodies, contacts, or media contents in these events.

Meta may also receive standard SDK signals such as app activation and advertising identifiers, subject to Meta’s policies and your device settings.

Third-party policy: [Meta Privacy Policy](https://www.facebook.com/privacy/policy/)

## 6. AIO Premium (Android)

AIO Premium is an optional paid subscription that unlocks features such as higher free-tier limits and (when monetization is enabled) backup.

Purchases and restores are processed by Google Play Billing. RevenueCat helps us verify entitlements. RevenueCat may receive an anonymous app user ID, purchase/entitlement status, device identifiers (including advertising ID where available), and a Meta anonymous ID used to match attribution.

Card numbers and full payment credentials are handled by Google Play, not by AppForge.

This is separate from in-app “subscription reminder” notes, which are local reminders you create about third-party services you pay for elsewhere.

Third-party policies:

- [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy)
- [Google Play Privacy Policy](https://policies.google.com/privacy)

## 7. Reminders & Remote Delivery

Reminder notifications use Firebase Cloud Messaging.

- AIO creates an anonymous Firebase Authentication user (no email/password AIO account).
- An FCM token and device metadata (platform, flavor, timezone, optional RevenueCat app user ID) may be stored in Firebase (Firestore).
- Schedule timing metadata may be stored (type, note/item IDs, payload identifiers, next fire time, recurrence rules). Reminder title and body text are not uploaded; they are resolved on the device from your local notes when a message arrives.
- AppForge-operated Cloud Functions may send data-only FCM messages so the device can show the reminder.

Uninstalling the app or clearing app data removes local note content. You can also revoke notification permission in system settings.

The same Firebase user record also holds category usage counts, first onboarding answers, and Premium status. See §8.

## 8. Category Usage Counts

This collection uses the Firebase services already started for reminder delivery. It adds no new device permission and shows no permission prompt.

**What is stored.** On your Firebase user document, AIO keeps:

- For each of the 10 categories (Notes, Expenses, Voice Memos, Belongings, Business Cards, Links, Subscriptions, Text Snippets, Reminders, and Documents): the current number of notes, and the current number of items inside those notes. On the Firebase record those categories are stored as `notes`, `expenses`, `voiceMemos`, `belongings`, `businessCards`, `links`, `subscriptions`, `textSnippets`, `reminders`, and `documents`.
- Counts are exact. A text note with a checklist counts the checklist lines. A plain text note counts as 0 items.
- Your first onboarding answers, once they have been saved on the device: the categories you picked, the starter category, and whether you finished or skipped onboarding. Picked and starter categories use the same category names as the counts.
- Whether AIO Premium is active, and if it is active, whether the current plan is monthly, quarterly, or yearly. If Premium is not active, the plan is stored as empty. This Premium status is a separate field from the category counts and onboarding answers.
- The installed app version and build number. These are written the first time they are sent, and again only when the version or build number changes.
- The Firebase anonymous user ID (the document ID) and, when RevenueCat is configured, the RevenueCat app user ID already stored on that document.
- The time the counts were last written, and the last-seen time already used for reminders.

**What is not stored.** Titles, note text, checklist text, amounts, contact details, file names, file contents, photos, voice recordings, and local note IDs are not written to this usage record.

**When it is sent.** After onboarding is finished or skipped, AIO sends the counts, onboarding answers, and Premium status when online services finish starting, when onboarding completes, and when you leave the app if the counts, saved onboarding answers, or Premium status changed. The launch send happens even if the numbers are unchanged, so a returning user is counted again after an inactive cleanup. The app version and build number are sent with that write only when they have not already been stored for this install, or when they change. If local notes cannot be read, AIO skips the write instead of sending zeros. Nothing is sent before onboarding is done.

**Latest value only.** If you had 5 expense notes and later have 10, the stored expense note count becomes 10. Earlier counts are not kept as a history.

**Why.** AppForge uses these totals to see which categories people actually keep notes in, to compare onboarding picks with later use, and to see whether a user has Premium and which plan they are on, so the app can be improved.

**Where.** Google Firebase Firestore, in the same `users` document used for reminder delivery. AppForge reads the records to produce category totals. The report can include the Firebase ID, RevenueCat ID, and Premium status.

**Who is included.** People who already use the app are counted the next time they open an updated build. Onboarding answers from before this update were never saved, so those fields stay empty for those installs. Replaying onboarding from Settings does not replace the first saved answers. Uninstalling or clearing app data can create a new Firebase ID on the next install, so one person may appear more than once until the old record is cleaned up.

**Documents category.** Files attached from other items are saved as Documents notes, so that category’s count can include those files.

**No in-app prompt or switch.** AIO does not ask for a separate analytics choice for this collection, and there is no in-app switch to turn the counts off. You can email appforge91@gmail.com and ask us to delete the Firebase user record linked to your Firebase ID. Clearing app data or uninstalling stops further sends from that install. The stored record is also removed by the inactive cleanup in §15.

AIO still does not include Firebase Analytics or another product-analytics SDK. Meta onboarding events remain as described in §5.

## 9. Optional Email Feedback

AIO does not include a crash-reporting or performance-tracing SDK such as Crashlytics or Sentry.

If you choose to send feedback, the app opens your device’s email app with a draft that may include feedback type, optional area, app version, build number, and platform. Whatever you include in that message (and any attachments you add) is sent through your email provider to AppForge.

We do not automatically attach screenshots, device logs, or note contents.

## 10. Link Previews

When you save certain links, AIO may request page metadata or preview images from that website (and providers such as TikTok oEmbed or YouTube thumbnails).

Those servers receive a normal request from your device (such as IP address and User-Agent).

## 11. On-Device OCR

Text recognition for business cards and book notes runs on your device using Google ML Kit.

AppForge does not operate a server that receives those images for OCR.

## 12. App Updates (Android)

On Android, AIO may use Google Play’s in-app update API to check for and apply updates. That contact is with Google Play, not an AppForge note server.

## 13. What We Do Not Do

- No display ads or ad-mediation SDKs in the app.
- No sale of personal data.
- No Crashlytics, Sentry, or Firebase Analytics SDK.
- No upload of note titles, note text, amounts, contacts, files, or note IDs as part of the category usage counts, onboarding answers, or Premium status in §8.
- No App Tracking Transparency prompt for advertising on iOS (Meta App Events and Premium billing paths described above are Android-focused in the current app).
- No separate email/password AIO cloud account, and no AppForge-hosted database of your full note contents.
- No access to your device contacts list or location sensors.
- We do not process your payment card numbers ourselves (Google Play handles Premium payments).

## 14. Who We Share Data With

- **Google** — Sign-In, Drive app-data backup, on-device ML Kit / related Google libraries, Google Play (billing and updates), and Firebase (Auth, FCM, Firestore) for reminder delivery. Firestore also stores the category usage counts, first onboarding answers, and Premium status described in §8.
- **Meta** — App Events / attribution on Android (see §5).
- **RevenueCat** — Premium entitlements and related identifiers on Android when monetization is active (see §6). The RevenueCat app user ID may also sit on the Firebase user record used for reminders and usage counts.
- **Websites / CDNs you link to** — when fetching link previews.
- **Apps you choose** — when you share content out of AIO or open phone, email, or web links.
- **Your email provider and AppForge** — only if you send us feedback by email.

Third-party policies:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [Meta Privacy Policy](https://www.facebook.com/privacy/policy/)
- [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy)

## 15. Retention

- **On device:** until you delete the content or uninstall the app. First onboarding answers stay on the device so they can be sent again if a send did not finish.
- **Google Drive backup:** until you delete it or revoke Google access.
- **Firebase (remote reminders and usage counts):** device tokens, schedule metadata, latest category counts, first onboarding answers, and Premium status stay until they are overwritten or cleaned up. A scheduled cleanup deletes a user record, including usage counts, after 30 days without a last-seen update. Opening the app again writes the current counts and Premium status back. Uninstalling or clearing app data stops updates from that install; the Firebase record remains until cleanup or a deletion request. Retention is also subject to applicable law.
- **Meta / RevenueCat:** retained under those providers’ policies for events, attribution, and purchase records.
- **Email feedback:** until we handle your request and delete it, unless we must keep it longer to comply with law.
- **Link-preview cache:** temporary on-device cache.

## 16. Security

Data is stored in the app sandbox.

Optional backups are encrypted on-device (Argon2id + AES-256-GCM) before upload.

No method is 100% secure. Protect your device and your recovery key.

## 17. Your Choices

You can:

- Use AIO without Google Sign-In (local only).
- Use AIO without purchasing AIO Premium.
- Sign out / revoke Google Drive access in Google account settings.
- Delete notes in-app and clear backup if enabled.
- Control camera, mic, photos, and notifications in system settings.
- Control advertising / ad-personalization settings in your Android system settings (affects advertising ID availability).
- Choose not to send feedback, and avoid including sensitive information in any email you send us.
- Email us to request deletion of feedback you previously sent.
- Email us to request deletion of the Firebase user record that holds reminder metadata, category usage counts, onboarding answers, and Premium status. Include enough detail for us to find the record, such as the Firebase ID if you have it. There is no in-app prompt or switch for the usage counts.

## 18. Children

AIO is not directed at children under 13 (or the minimum digital-consent age in your country).

Do not use the app to store children’s personal data unless you are allowed to do so.

## 19. International Transfers

If you use Google Sign-In/Drive, Meta App Events, RevenueCat, Google Play, Firebase, or link previews, data may be processed in countries other than yours under those providers’ terms.

If you email us feedback, your message may also be processed by your email provider in other countries.

## 20. Your Rights

Depending on where you live, you may have rights to access, correct, delete, or restrict processing of personal data, and to lodge a complaint with a regulator.

Category usage counts, onboarding answers, and Premium status stored in Firebase are linked to the Firebase anonymous ID and, when present, the RevenueCat app user ID. You may ask us to access or delete that record by emailing us.

- **India (DPDP):** contact us to exercise applicable rights under Indian law.
- **EEA/UK (GDPR):** you may request access, rectification, erasure, restriction, or objection, and complain to your supervisory authority.
- **California (CCPA/CPRA):** we do not sell personal information or share it for cross-context behavioral advertising as those terms are commonly understood for “sale.” Limited advertising identifiers may be used for attribution via Meta/RevenueCat as described above. You may request to know or delete personal information we hold (for example, feedback you emailed us, or a Firebase usage record) by emailing us.

**Contact:** appforge91@gmail.com

We will respond as required by applicable law.

## 21. Changes

We may update this policy.

We will change the Last updated date and, where required, provide additional notice in the app or store listing.

## 22. Contact

AppForge

**Email:** appforge91@gmail.com
