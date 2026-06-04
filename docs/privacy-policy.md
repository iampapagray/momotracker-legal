# Privacy Policy — MoMo Tracker

**Last updated:** June 4, 2026
**Developer:** John Graham ([@iampapagray](https://github.com/iampapagray))
**Contact:** iampapagray@gmail.com

---

## Overview

MoMo Tracker is a personal finance app built for Ghanaian Mobile Money users. Your privacy is a core design principle of this app. All financial data is stored **locally on your device by default** — no account is required and no transaction data is sent to any server as part of normal app use.

---

## 1. Data We Collect and How It Is Used

### 1.1 Transaction Data
All MoMo transaction data parsed by the app (amounts, dates, counterparties, categories, balances) is stored exclusively in a SQLite database **on your device**. This data is never transmitted to MoMo Tracker servers or any third party as part of the free plan.

### 1.2 Clipboard Access (iOS)
On iPhone and iPad, the app may detect when MoMo SMS text is present on your clipboard and display a prompt to import it. The app reads clipboard content **only when you tap the import prompt**. No clipboard data is stored beyond the moment of import, and nothing is sent externally.

### 1.3 Push Notifications
The app sends local push notifications (budget alerts, savings goal reminders, bill reminders) that are **generated entirely on your device**. No notification content is routed through external servers.

### 1.4 AI Monthly Report
When you generate an AI-powered monthly report, the app sends **anonymised, aggregated spending totals** to Anthropic's API (e.g. "Food: GHS 400, Transport: GHS 120"). No individual transaction details, counterparty names, phone numbers, or personally identifiable information are included in this request. The aggregated figures are used solely to generate the report text and are not retained by Anthropic beyond the API call.

### 1.5 Cloud Backup (Tracker Plus — opt-in)
Users who subscribe to Tracker Plus may enable optional cloud backup. When enabled, your transaction data is encrypted and synced to Supabase, a third-party cloud database provider. This feature is **entirely opt-in** and can be disabled at any time from Settings. When disabled, no data is synced. Supabase's privacy policy is available at [supabase.com/privacy](https://supabase.com/privacy).

### 1.6 In-App Purchases and Subscriptions
Tracker Plus subscriptions are processed by **Apple** through the App Store. Subscription state is managed by **RevenueCat**, which receives your anonymised App Store receipt data to verify your subscription status. No payment card details are ever handled by MoMo Tracker. RevenueCat's privacy policy is available at [revenuecat.com/privacy](https://www.revenuecat.com/privacy).

### 1.7 Biometric Authentication
If you enable the biometric app lock, authentication is performed entirely by iOS (Face ID / Touch ID) through Apple's system APIs. Biometric data is never accessed, stored, or transmitted by MoMo Tracker.

---

## 2. Data We Do Not Collect

We do not collect:
- Your name, email address, or phone number (no account required for free use)
- Individual MoMo transaction records on any server
- Device identifiers for advertising purposes
- Location data
- Contacts

---

## 3. Third-Party Services

The following third-party services may process limited data as described above:

| Service | Purpose | Privacy Policy |
|---|---|---|
| Anthropic | AI monthly report generation (aggregated data only) | [anthropic.com/privacy](https://www.anthropic.com/privacy) |
| Supabase | Cloud backup for Tracker Plus subscribers (opt-in) | [supabase.com/privacy](https://supabase.com/privacy) |
| RevenueCat | Subscription management | [revenuecat.com/privacy](https://www.revenuecat.com/privacy) |
| Apple App Store | Payment processing for subscriptions | [apple.com/legal/privacy](https://www.apple.com/legal/privacy/) |

---

## 4. Data Retention and Deletion

- All locally stored data (transactions, budgets, goals, settings) can be permanently deleted by uninstalling the app.
- If you use cloud backup (Tracker Plus), you can delete your cloud data at any time from **Settings → Account → Delete Cloud Data**.
- We do not retain any transaction data on our servers for free plan users.

---

## 5. Children's Privacy

MoMo Tracker is not directed at children under the age of 13. We do not knowingly collect personal information from children under 13. If you believe a child has provided personal information through the app, please contact us at iampapagray@gmail.com and we will delete it promptly.

---

## 6. Changes to This Policy

We may update this Privacy Policy from time to time. Changes will be posted at this URL with an updated "Last updated" date. Continued use of the app after changes are posted constitutes acceptance of the revised policy.

---

## 7. Contact

If you have any questions about this Privacy Policy, please contact:

**John Graham**
Email: iampapagray@gmail.com
GitHub: [@iampapagray](https://github.com/iampapagray)
