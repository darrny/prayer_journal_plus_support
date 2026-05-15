---
title: App Review Notes Draft
permalink: /review-notes/
---

# App Review Notes Draft

Prayer Journal Plus is an iPhone-only SwiftUI app.

## App Behavior

- No account is required.
- No backend is used.
- No analytics, ads, tracking, or third-party SDKs are included.
- Journal content is stored locally on the device.
- Guided reflections are generated from local templates, not from a paid AI/API
  service.
- The Scripture companion uses bundled World English Bible excerpts.
- Daily prayer reminders are optional local notifications. Notification
  permission is requested only if the user enables reminders in Settings.

## Subscription Behavior

Manual prayer journaling is free and unlimited. Plus subscriptions unlock
unlimited guided reflections. Daily prayer reminders are not paywalled.

StoreKit 2 purchase and restore flows are implemented in app code. The local
StoreKit configuration file is `PrayerJournalPlus/Resources/Products.storekit`.

Public support and privacy URLs are prepared through the public support repo:

- Privacy Policy: `https://darrny.github.io/prayer_journal_plus_support/privacy-policy/`
- Support: `https://darrny.github.io/prayer_journal_plus_support/support/`

## Faith Content Guardrail

The app does not present generated reflections as clergy, prophecy, pastoral
care, therapy, crisis support, or guaranteed spiritual direction.

## Test Account

No test account is required.

## Remaining Before Submission

- Enroll Apple Developer Program.
- Create bundle identifier and App Store Connect app record.
- Create matching subscription products and subscription group.
- Configure banking, tax, agreements, screenshots, and app privacy answers.
