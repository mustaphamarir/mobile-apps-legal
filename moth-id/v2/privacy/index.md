---
layout: default
title: Moth Identifier V2 Privacy Policy
---

# Moth Identifier V2 Privacy Policy

Effective date: December 6, 2026. Published December 13, 2026.

Mustapha Marir, an individual developer based in the United States, publishes Moth Identifier for Android (package `com.marirfam.mothid`). For privacy questions or support, email [marirfam@gmail.com](mailto:marirfam@gmail.com). This policy covers V2. The separate [V1 privacy policy](https://mustaphamarir.github.io/mobile-apps-legal/moth-id/v1/privacy/) covers the earlier Flutter app.

Availability of the app, AI identification and subscriptions can vary by location and service provider. Google publishes its [supported Gemini API regions](https://ai.google.dev/gemini-api/docs/available-regions).

## Age eligibility and local preferences

Moth Identifier V2 is intended for adults aged 18 or older. You do not need an app account. Before using AI identification, choose your age group. The app stores your eligibility choice on your device without asking for your date of birth or sending your choice to Gemini. You can contact us if you chose the wrong age group or have reached the minimum age. Your language, Analytics preference and free identification state are also stored on your device.

## Camera, photos and identification

You can take a photo with the camera or select one using the system gallery picker. When you request identification, the app sends a prepared copy of that photo, the app version, its language and a Play Integrity token over HTTPS to our backend hosted on Cloudflare Workers. Google Play Integrity evaluates information about the app, device and request to protect the service against abuse. The Worker forwards the prepared photo and identification instructions to Google Gemini and returns the result to your device. The app does not ask you to submit personal details or location information. We use the photo you submit to provide the identification you request. Avoid submitting photos containing people, location details or sensitive personal information.

Optional storage for GenerateContent and Interactions is disabled in the Gemini project configured for Moth Identifier. The Worker also requests that optional storage be off and does not intentionally write submitted photos to a photo database. Cloudflare and Google can process network, security or service information. Google may retain and review inputs and outputs for abuse monitoring and legal purposes under the applicable Gemini terms. Under those terms, Google does not use paid service prompts and responses to improve its products. Where unpaid service terms apply, Google may use submitted images and responses for product improvement, including human review. Our production Worker runs on Workers Free. Cloudflare retains operational log events written to Workers Logs for three days. Other Cloudflare service data, including account and security records, may have different retention periods. [Cloudflare Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/) Other provider records may also be held for security, troubleshooting or legal obligations. [Google Gemini API terms](https://ai.google.dev/gemini-api/terms)

## Collection, storage and backup

When you save an identification, the app stores the result in a private SQLite database and keeps a saved copy of the photo in private app storage. Delete a saved entry in Collection to remove the local entry and its saved photo. This does not remove your original gallery photo, existing backup copies, or data already processed by a provider.

Android backup is enabled. Depending on Android, your backup and device transfer settings and service limits, eligible app data may be copied to a backup or transferred to another device. This can include saved records, photos and preferences. Manage backups through Android or your Google account. Removing the app does not necessarily remove backup copies or provider-held records. [Android backup information](https://developer.android.com/identity/data/autobackup)

## Optional Analytics and essential configuration

Firebase Analytics is off by default. If you allow it in Settings, Firebase can collect app activity, including supported purchase-related events, app and device information, coarse geography inferred from network information, and a pseudonymous Analytics identifier so we can understand app usage. The app’s own Analytics events use limited categories and do not include photos, emails, identification text or raw errors. The app denies advertising consent and disables Firebase advertising ID collection. You can decline Analytics or turn it off in Settings without losing access to the app. Turning it off stops future collection once the change takes effect. You may separately ask about data collected before withdrawal.

For the V2 Analytics property, event-level and user-level data retention are each set to two months. New activity does not restart the user retention period. Google deletes expired data during its monthly deletion cycle. Standard aggregated reports can cover longer periods. These settings apply to this Analytics property. Earlier versions may have used a different property, and billing, security, backups and other provider records have their own retention rules. [Google Analytics retention](https://support.google.com/analytics/answer/7667196)

Firebase Remote Config and Firebase Installations use app, device and installation information, including an installation identifier, to deliver app settings and maintenance information. These services support essential app operation and are separate from optional Analytics. V2 does not include the Firebase Crashlytics reporting integration. Earlier versions may have sent diagnostics to their configured providers. Upgrading does not automatically erase those records. [Firebase data handling](https://firebase.google.com/support/privacy)

## Subscriptions and billing

Google Play processes payment, renewal, cancellation and refunds. The app does not receive full payment card details. Google Play and RevenueCat process purchase and subscription records, store tokens or receipts and pseudonymous identifiers to provide and restore Pro and keep entitlement status current. Google Play Real-time Developer Notifications inform RevenueCat of subscription changes relevant to your access. You can manage or restore a subscription in Settings and cancel through Google Play Subscriptions. Deleting a local record or requesting privacy deletion does not cancel or refund a subscription.

## International processing and retention

Our providers and their service partners may process information in countries outside the country where you live. This can include service operation, security, payments and backup or device transfer. The applicable safeguards and the rights available to you depend on the provider, processing and jurisdiction.

Local records generally stay on the device until you delete them. Providers can keep different records for different purposes. Usage information is subject to the applicable Analytics settings. Security and operational records can be held to detect abuse and investigate issues. Billing records may be kept to verify purchases, resolve disputes and meet legal obligations. We retain support correspondence as needed to respond, verify actions taken and meet applicable obligations.

## Privacy choices and rights

Email [marirfam@gmail.com](mailto:marirfam@gmail.com) to request access, correction or deletion, ask about international processing, or exercise other rights available under the law that applies to you. Depending on that law, you may also have rights to object, restrict processing, receive a copy in a portable form, withdraw consent or complain to your data protection authority. You can turn off optional Analytics at any time in Settings.

Tell us which app version and type of record your request concerns. We ask only for information reasonably needed to locate the record and verify the request. We may explain limits imposed by security, provider retention, billing or applicable legal duties. For records held by Google Play or Android backup, you may also need to use your Google account. Never send passwords, full payment details or sensitive photos with a request.
