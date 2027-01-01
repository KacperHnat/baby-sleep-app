<p align="center"><img src="images/icon.png" width="120" alt="A cartoon baby asleep in a starry sleeping bag"></p>
<h1 align="center">Starry Baby</h1>
<p align="center">A calm sleep, feed and growth tracker for Android. No ads. Your records stay on your phone unless you choose to share a child.<br>Called Baby Sleep up to version 1.10.</p>
<p align="center"><a href="https://github.com/KacperHnat/baby-sleep-app/raw/main/baby-sleep.apk"><b>Download version 1.12 for Android</b></a><br>Android 7.0 or newer, less than 1 MB</p>

> **This is just a fun project made with [Claude](https://claude.ai), Anthropic's AI assistant. It is nothing serious:** not a company, not a medical product, and it comes with no promises. Use it for fun and don't rely on it for your baby's health or safety.

<p align="center"><img src="images/today.png" width="24%" alt="Today: the day drawn as an arch across the sky"> <img src="images/history.png" width="24%" alt="History: sleep per day as bars"> <img src="images/guide.png" width="24%" alt="Guide: a list of topics"> <img src="images/night.png" width="24%" alt="The dark theme at night"></p>
<p align="center"><sub>Screenshots use sample data.</sub></p>

## What it does

- **Sleep:** one tap when your baby falls asleep and one when they wake, with interruptions, history and statistics.
- **Next nap and bedtime:** an estimate that starts from typical ranges for the age and learns from your own records.
- **Feeds and nappies:** breast (left or right), bottle and solids, wet and dirty.
- **Medicine and temperature:** what was given and when, with the NHS advice for a high or low temperature at your baby's age. It never works out doses.
- **Summary for a visit:** one page for the doctor or health visitor, to show or print.
- **Sounds:** lullabies, white noise, rain and more, with a timer that fades out. They keep playing with the screen off.
- **Lock screen timer and widget:** see how long your baby has slept, and end the sleep, without opening the app.
- **Share with the other parent:** by invite only, over your home Wi-Fi or through Google Drive.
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

Your records stay on your phone unless you choose to share a child with the other parent. The full [privacy policy](https://kacperhnat.github.io/baby-sleep-app/privacy.html) has the details.

- **Wi-Fi sharing** swaps records directly between your phones and puts nothing online.
- **Google Drive sharing** keeps an encrypted copy in each parent's own Google Drive. Only the phones you invite have the key, so not even Google or the maker of this app can read it.
- **Stopping:** when you stop sharing, your online copy is deleted at once, or as soon as you have internet, and the other parent's when they next open the app. The same happens after 14 days with nothing logged, for your safety and privacy.

Apart from Google Drive sharing, the app goes online only to look in this repository for a new version and download it when you say so. If you report a bug or suggest a feature, your own email app opens and you send the message yourself. It has no ads and no analytics. If phone backup is on, Android may include the app's records, but not journal photos, recordings or sharing keys, in your own backup.

## What it asks for, and why

| Permission | Why |
|---|---|
| Notifications | Reminders you set, the sleep timer and the sound that is playing |
| Exact alarms, run at startup | So reminders arrive on time, also after a restart |
| Microphone | Voice notes, only while you record |
| Internet | Checking for and downloading new versions, and sharing if you choose it |
| Wi-Fi multicast | Finding the other parent's phone at home |
| Keep running in the background | Playing sounds with the screen off |
| Install apps | Installing a new version of this app, after you confirm |

It does not ask for your location, contacts, calls, messages or camera.

## Safety checks on version 1.12

Run on 1 January 2027 by the maker of the app, with free tools. They are not a certificate, and Google has not reviewed this app.

| Check | Result |
|---|---|
| [VirusTotal](https://www.virustotal.com/gui/file/2bfbc7b6ec55f3960b8f36479130d27532ac394465b645e2ee786681422bedd4), many antivirus programs | 0 of 66 flagged the file as malicious |
| [APKiD](https://github.com/rednaga/APKiD), hidden or disguised code | None found |
| [Gitleaks](https://github.com/gitleaks/gitleaks), passwords or keys left in the app | 1 found, left in on purpose, explained below |
| [mobsfscan](https://github.com/MobSF/mobsfscan), security review of the code | 4 points to review, explained below |
| Signature | Valid (APK Signature Scheme v2 and v3) |

<details><summary>The key found by Gitleaks</summary>

It is the public Google key that Google Drive sharing needs. It is not a password: Google refused it when it was tried from outside the app, and it gives no access to anyone's files. Each parent signs in with Google themselves.

</details>

<details><summary>The 4 points from mobsfscan</summary>

- **Runs on Android 7:** old phones no longer get security updates from their makers. Use a phone that still does if you can.
- **Allows backup:** on purpose, so that your records can come back on a new phone.
- **Page and app talk to each other:** the page is built into the app and is blocked from reaching anything on the internet except Google Drive, which it uses only for sharing.
- **Opens a screen it was handed:** this is Android's own install question. The part that receives it is closed to other apps.

It also listed general suggestions, such as detecting modified phones, which this app does not do.

</details>

To check that your download is the original file, compare its SHA-256:

```
2bfbc7b6ec55f3960b8f36479130d27532ac394465b645e2ee786681422bedd4
```

The signing certificate's SHA-256 is `49913ad438993be5239ec079b69975009e8634bb7d0e81b7645a484e0c031581`.

## Versions

- **1.12:** choose left or right for a breast feed. Sharing no longer stops for both parents when one phone stays closed for 14 days.
- **1.11:** new name, Starry Baby. Share a child with the other parent, nappies, medicine and temperature, a summary for the doctor, sounds and music, a lock screen timer, a widget, and a credits page.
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
