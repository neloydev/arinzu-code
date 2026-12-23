# Privacy Policy — Arinzu Code

**Effective Date:** December 2026  
**Developer:** Aura Vibes (Neloy Chandra Deb)

Arinzu Code ("the App") is an on-device coding assistant and developer workbench for Android. This Privacy Policy explains what data we collect, how it is used, and how you can delete it.

## 1. Information We Collect
- **Account Information (Optional):** If you sign up using Firebase Authentication, we collect your email address, display name, and Firebase Cloud Messaging (FCM) token to manage your account and deliver task notifications.
- **User-Configured AI Providers:** Your API keys, prompts, chat history, and workspace project files are stored locally on your device. When you send a prompt, it is transmitted directly to the third-party AI provider you selected.
- **Advertising:** For free-tier users, the App integrates Unity Ads, which may collect device identifiers (including Android Advertising ID) and ad interaction diagnostics in accordance with Google Play policies.

## 2. Permissions Used
- **Internet & Network State:** Required to communicate with your configured AI providers and Firebase services.
- **Microphone (`RECORD_AUDIO`):** Used only when you explicitly activate voice input or wake-word mode.
- **Notifications & Foreground Service (`POST_NOTIFICATIONS`, `FOREGROUND_SERVICE_DATA_SYNC`):** Used to keep long-running coding tasks running reliably in the background and notify you when tasks finish.

## 3. Data Security
- All network traffic uses HTTPS by default (`cleartextTrafficPermitted="false"`), except strictly `localhost` / `127.0.0.1` for local live web preview.
- Android cloud backup is disabled (`android:allowBackup="false"`) to protect your locally stored API keys and project files.

## 4. Account & Data Deletion
You can permanently delete your account and cloud profile data at any time directly inside the App via **Menu → About → Delete Account & Data**, or by contacting us at `https://t.me/aura_vibes_itachi`.

## 5. Contact
If you have any questions about this Privacy Policy, contact **Aura Vibes** via Telegram: https://t.me/aura_vibes_itachi
