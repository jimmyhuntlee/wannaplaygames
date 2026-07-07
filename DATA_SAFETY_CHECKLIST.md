# Google Play Data Safety Checklist for HORMUZ ESCORT
Configuration assumed: AdMob + Firebase Analytics, no login, no account system, no precise location, no contacts, no camera, no microphone, no user-generated content.

## Data collection
Answer: Yes, this app collects or shares user data through third-party SDKs.

## Data types to declare
1. Location
- Approximate location
- Reason: IP address may be used to estimate general location for ads/analytics.
- Purpose: Advertising or marketing, Analytics, Fraud prevention/security/compliance
- Shared: Yes, with Google services

2. App activity
- App interactions
- In-app search history: No
- Installed apps: No
- Other user-generated content: No
- Other actions: only if your SDK/events track gameplay actions
- Purpose: Analytics, Advertising or marketing, App functionality
- Shared: Yes, if handled by Google SDKs

3. App info and performance
- Crash logs: Yes, only if Firebase Crashlytics or SDK diagnostics are included
- Diagnostics: Yes
- Other app performance data: Yes
- Purpose: Analytics, App functionality, Fraud prevention/security/compliance
- Shared: Yes, with Google services

4. Device or other IDs
- Device or other IDs: Yes
- Advertising ID / app instance ID / device identifiers may be used by AdMob and Firebase Analytics.
- Purpose: Advertising or marketing, Analytics, Fraud prevention/security/compliance
- Shared: Yes, with Google services

## Data types usually NO for this game
- Name
- Email address
- Phone number
- User IDs created by your own account system
- Address
- Contacts
- Photos or videos
- Audio files
- Files and docs
- Calendar
- Precise location
- Health and fitness
- Financial info
- Messages
- Web browsing history

## Security practices
- Is data encrypted in transit? Yes
- Can users request data deletion? Use your contact email for requests. If no account system exists, explain that you do not maintain a separate user account database.
- Is app independently validated against a global security standard? No, unless you have a valid certification.

## Important notes
Update this checklist if you add login, purchases, leaderboards, cloud save, Firebase Crashlytics, push notifications, Google Play Games Services, or any custom server.
