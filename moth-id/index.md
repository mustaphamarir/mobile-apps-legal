---
layout: default
title: Moth Identifier Privacy Policy
description: Privacy policies and data deletion requests for Moth Identifier
---

# Moth Identifier Privacy Policy

Mustapha Marir, an individual developer based in the United States, publishes Moth Identifier for Android (`com.marirfam.mothid`). Choose the policy for your installed version.

- [Version 2.0 privacy policy]({{ '/moth-id/v2/privacy/' | relative_url }}) — effective December 6, 2026
- [Version 1.0 privacy policy]({{ '/moth-id/v1/privacy/' | relative_url }}) — archived as published June 19, 2026

## Version 1 update effective December 13, 2026

This update supersedes the archived statements about the developer’s location, identification provider, feedback and advertising.

**Identification.** When you request a scan, the current version 1 backend on Cloudflare Workers forwards the prepared image to Google Gemini for moth identification. The NVIDIA reference in the archive describes the earlier notice. Avoid photos containing people, personal details or location information. Google may retain inputs and outputs for safety and abuse monitoring. Under the [Gemini API terms](https://ai.google.dev/gemini-api/terms), Google may also use content processed under unpaid services to improve products, including through human review where applicable. Paid service inputs and outputs are excluded from product improvement under those terms.

**Optional feedback.** If you submit the in-app contact form, the app sends your message, subject, app version, platform and any name and reply email you provide over HTTPS to the version 1 Worker. The handler validates the request and returns an acknowledgement. It can log the subject, message length, platform, app version and whether contact fields were supplied. It does not save the name, email address or message text in that log or forward the message to a support inbox. For a reply, email [marirfam@gmail.com](mailto:marirfam@gmail.com).

**Advertising and diagnostics.** For version 1, Google Mobile Ads (AdMob) may process IP addresses, approximate location, device identifiers, ad interactions and diagnostics for advertising, measurement and fraud prevention when requesting or displaying ads. Sentry may receive crash and error reports. These services are separate from optional Firebase Analytics in version 2.

## Request data deletion

For either version, email [marirfam@gmail.com](mailto:marirfam@gmail.com) with “Moth Identifier deletion” in the subject. Include the app version, the type of data and, if relevant, the approximate date. We may need additional information to verify your request and locate records. Do not send passwords, payment details, complete receipts or photos.

- **Saved photos and identifications** stay on your device until removed. Delete a saved entry in Collection to remove the local copy. Manage gallery originals and Google backups separately.
- **Support, analytics, purchase and diagnostic records** can be requested for deletion. We delete records we can identify and control when retention is no longer required. We explain any limits or provider steps, including when we cannot safely match a pseudonymous record to you.
- **Retention** varies by record. In version 2, Workers Logs events are retained for three days and Firebase Analytics event and user data for two months, with monthly expiry processing. Aggregated reports may persist longer. Security, support and billing records may be retained as needed for abuse prevention, request handling, disputes or legal obligations. These periods vary by provider and purpose. Deletion does not cancel a Google Play subscription or automatically remove records held by Google Play.
