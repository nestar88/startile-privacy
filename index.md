---
title: Startile privacy policy
---

# Startile privacy policy

_Effective 18 December 2026_

Startile is a home screen (launcher) app for Android. It has no accounts, ads, analytics or
tracking. It does not sell your data, and it doesn't share it except as described under
"What leaves your phone".

**Developer contact:** Nesta Labs, [nestalabs@outlook.com](mailto:nestalabs@outlook.com)

## What stays on your phone

Startile reads the following only to show it on your screen. None of it is sent anywhere.

| What | When | Why | Kept? |
|---|---|---|---|
| Notifications: app, count, title and text, what's playing | Only if you turn on notification access | Counts and message previews on tiles; album art on the Music tile; the list in the action center | Message text is never saved. To keep a count after you dismiss a notification, Startile saves only the app's package name, a one-way hash of each notification's system key, and a time. |
| Calendar: title, time and place of your next event | Only if you allow calendar access | The Calendar tile | No |
| Contacts: contact photos only (no names, numbers or other details) | Only if you allow contacts access | The People tile's mosaic | No |
| Photos you pick | Only the pictures you choose in Android's photo picker | The Photos tile and the Start background | Small re-encoded copies inside Startile's private storage, with all photo metadata (including location) removed. Startile can't see the rest of your photos. |
| Your installed apps, and their icons' colours | Always | Listing apps and showing them as tiles; the optional app colours for tiles | Your tile layout and folders. A copy of your tiles' names, colours and icons, so Start appears at once after Android closes Startile; it's in the cache folder, which Android may clear and which isn't backed up. Icon colours are worked out on the phone. |
| Replies you type in the action center | Only when you tap *reply* under a notification | Handed straight to that app through its own reply button, as Android's notification shade does | No. Startile keeps no copy and sends it nowhere else. |
| Apps in your work profile and private space, and whether they're paused or locked | Always (the private space only on Android 15 and newer, and only while Startile is your home screen) | Listing them, greyed out while paused; the private section of All apps | No. Private space apps are never placed on Start, saved in your layout or shown while it's locked. |
| Shortcuts you add to the home screen from other apps | Only when you tap *add* on Startile's *add to start* box | The shortcut's tile | Only its app's package name, the shortcut's ID and your profile number, in your tile layout. |
| Battery level, next alarm | Always | The Settings and Clock tiles; the action center | No |
| Whether Wi-Fi, Bluetooth, location, airplane mode, battery saver, mobile data, NFC and the flashlight are on; the ringer mode; rotation and brightness | When the action center is open | Lighting its quick action squares | No. With "modify system settings" allowed, Startile changes only rotation and brightness, and only when you tap them. |

## What leaves your phone

**Weather, only if you allow location access and the Weather tile is on.** Startile uses your
approximate location while it's on screen, never in the background. It rounds the location to two decimal places (about
1 km) and sends it over an encrypted (HTTPS) connection to [Open-Meteo](https://open-meteo.com), a free
weather service, to get the forecast. As with any internet request, Open-Meteo also sees your
phone's IP address. See [Open-Meteo's terms and privacy policy](https://open-meteo.com/en/terms).
Android's built-in geocoder, provided by your phone's maker or Google, turns the location into a place
name. No account, identifier or other data is sent.

Nothing else leaves your phone. The built-in start pictures are drawn on the phone itself; nothing is downloaded.

## Backups

Android may back up Startile's tile layout and appearance settings to your own backup account
(for example Google One), and copy them when you move to a new phone. Kept counts, your location
and your photos are never included.

## Your choices

- Each live tile can be turned off in Startile's settings (**live tiles** page).
- Any access can be withdrawn at any time in Android's settings.
- Uninstalling Startile deletes everything it stored. Startile has no servers and keeps no data about you anywhere else.

## Children

Startile is not directed at children under 13, and it collects no personal information from anyone.

## Changes

Any change to this policy will be posted here and in the app (**Settings → about → Privacy
policy**), with a new effective date.
