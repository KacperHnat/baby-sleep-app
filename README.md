<p align="center"><img src="images/icon.png" width="120" alt="A cartoon baby asleep in a starry sleeping bag"></p>
<h1 align="center">Baby Sleep</h1>
<p align="center">A calm sleep, feed and growth tracker for Android. No account and no ads. Your records stay on your phone.</p>
<p align="center"><a href="https://github.com/KacperHnat/baby-sleep-app/raw/main/baby-sleep.apk"><b>Download version 1.10 for Android</b></a><br>Android 7.0 or newer, less than 1 MB</p>

> **This is just a fun project made with [Claude](https://claude.ai), Anthropic's AI assistant. It is nothing serious:** not a company, not a medical product, and it comes with no promises. Use it for fun and don't rely on it for your baby's health or safety.

<p align="center"><img src="images/today.png" width="24%" alt="Today: the day drawn as an arch across the sky"> <img src="images/history.png" width="24%" alt="History: sleep per day as bars"> <img src="images/guide.png" width="24%" alt="Guide: a list of topics"> <img src="images/night.png" width="24%" alt="The dark theme at night"></p>
<p align="center"><sub>Screenshots use sample data.</sub></p>

## What it does

- **Sleep:** one tap when your baby falls asleep and one when they wake, with interruptions, history and statistics.
- **Next nap and bedtime:** an estimate that starts from typical ranges for the age and learns from your own records.
- **Feeds:** breast, bottle and solids.
- **Calendar and daily schedule:** plan any day to the minute, with reminders up to 2 days ahead.
- **Month by month guide:** growth, skills, sleep, feeding, teeth, checkups and UK vaccinations, with links to the NHS, WHO and published research.
- **Journal:** notes, photos and voice notes.
- **More than one child,** swiping between tabs, light by day and dark by night, and Help behind the gear.

The guide gives typical ranges. It is not medical advice. If something worries you, talk to your health visitor or GP. In an emergency in the UK, call 999.

## Install

1. On your phone, tap the download link above and open the file.
2. If Android asks, allow your browser to install apps. You can turn this off again afterwards.
3. Tap **Install**.

Already have the app? Install over the top of it and your records stay. Don't uninstall it first, because that deletes them. From version 1.5 the app tells you when a new version is ready.

## Privacy

Your records are kept in the app's private storage on your phone and are never uploaded by the app. It goes online for one thing only: to look in this repository for a new version and download it when you say so. If you report a bug or suggest a feature, your own email app opens and you send the message yourself. It has no ads, no analytics and no third-party code. If phone backup is on, Android may include the app's records, but not journal photos or recordings, in your own backup.

## What it asks for, and why

| Permission | Why |
|---|---|
| Notifications | Reminders you set |
| Exact alarms, run at startup | So reminders arrive on time, also after a restart |
| Microphone | Voice notes, only while you record |
| Internet | Checking for and downloading new versions |
| Install apps | Installing a new version of this app, after you confirm |

It does not ask for your location, contacts, calls, messages or camera.

## Safety checks on version 1.10

Run on 31 December 2026 by the maker of the app, with free tools. They are not a certificate, and Google has not reviewed this app.

| Check | Result |
|---|---|
| [VirusTotal](https://www.virustotal.com/gui/file/c6498855a8f1be8e566eaf7fe289cd43c9c794944b622c49132557d5e2fa6682), many antivirus programs | None had flagged the file when last checked, and the scan was still finishing |
| [APKiD](https://github.com/rednaga/APKiD), hidden or disguised code | None found |
| [Gitleaks](https://github.com/gitleaks/gitleaks), passwords or keys left in the app | None found |
| [mobsfscan](https://github.com/MobSF/mobsfscan), security review of the code | 4 points to review, explained below |
| Signature | Valid (APK Signature Scheme v2 and v3) |

<details><summary>The 4 points from mobsfscan</summary>

- **Runs on Android 7:** old phones no longer get security updates from their makers. Use a phone that still does if you can.
- **Allows backup:** on purpose, so that your records can come back on a new phone.
- **Page and app talk to each other:** the page is built into the app and is blocked from loading anything from the internet.
- **Opens a screen it was handed:** this is Android's own install question. The part that receives it is closed to other apps.

It also listed general suggestions, such as detecting modified phones, which this app does not do.

</details>

To check that your download is the original file, compare its SHA-256:

```
c6498855a8f1be8e566eaf7fe289cd43c9c794944b622c49132557d5e2fa6682
```

The signing certificate's SHA-256 is `49913ad438993be5239ec079b69975009e8634bb7d0e81b7645a484e0c031581`.

## Versions

- **1.10:** any child can be removed and brought back, or deleted for good after a typed confirmation.
- **1.9:** Report a bug and Suggest a feature, in Settings.
- **1.8:** a button in Settings to share the link to the app.
- **1.7:** a moving sky on every tab, Help behind the gear, Journal and Guide swapped.
- **1.6:** a cartoon baby, a calmer main page, a Baby tab, settings behind the gear, swiping, a moving sky, and light and dark by the clock.
- **1.5:** new look, Help tab, updates inside the app.
- **1.4:** Guide opens as a list of topics.
- **1.3:** journal with photos and voice notes, links to expert sources.
- **1.2:** several children, month by month guide, earlier reminders.
- **1.1:** history, estimates, feeds, calendar and schedule.
