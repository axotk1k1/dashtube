<div align="center">
<img src="docs/icon.png" width="160" alt="DashTube">

# DashTube

**YouTube on Android Auto: full screen or next to the map**

Version 1.2 · [Русский](README.md)
</div>

DashTube is made up of two apps:

- **DashTube**: feed, search and full-screen video
- **DashTube Split**: video next to Waze or Google Maps

Works on Android 11 and newer.

> [!WARNING]
> Video is for use while parked only. When the car starts to move, full-screen DashTube closes; next to the map the picture is hidden and only the sound goes on.

> [!NOTE]
> The apps' own menus and messages are in Russian. The screenshots and the button names below show what to look for.

## Screenshots

| Video next to the map | Full screen |
|---|---|
| <img src="docs/2-split-map.png" alt="DashTube Split: video next to the map"> | <img src="docs/1-fullscreen.png" alt="DashTube: full-screen player"> |
| **Video list next to the map** | **Quality and ad blocking** |
| <img src="docs/3-split-list.png" alt="DashTube Split: video list with the selection frame"> | <img src="docs/4-quality-noads.png" alt="Quality menu with the ad blocking switch"> |

<sub>Shown in the screenshots: Big Buck Bunny, © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).</sub>

## Download

- **[DashTube-v1.2.apk](https://github.com/axotk1k1/dashtube/releases/download/v1.2/DashTube-v1.2.apk)**
- **[DashTubeSplit-v1.2.apk](https://github.com/axotk1k1/dashtube/releases/download/v1.2/DashTubeSplit-v1.2.apk)**

SHA-256 checksums are in the [Russian description](README.md#скачать).

| Android | What to install |
|---|---|
| 15 and newer | both apps |
| 11 to 14 | DashTube only: the screen with the map is built in |

Root is not needed.

> [!TIP]
> Updating? Install the new versions over the old ones, both together on Android 15 and newer.

### Installation
1. Install the APKs on the phone.
2. In Android Auto's settings tap "Version" 10 times, then open "Developer settings" from the ⋮ menu and turn on "Unknown sources".
3. Open DashTube and DashTube Split on the phone and grant their permissions. The microphone is for voice search; location and speed are used to hide the video while driving. Split needs notifications for the «Рядом с картой» ("Next to the map") button.
4. **On Android 11 to 14** also do the step below.
5. Reconnect the phone to the car. If an icon is missing from the menu, check that the app is ticked in the launcher's app list in Android Auto's settings.

### Extra step for Android 11 to 14
On these versions Android Auto shows DashTube only if it was installed by Google's system installer and marked as coming from Google Play. The phone must have that installer (`com.google.android.packageinstaller`).

1. Open DashTube on the phone. It offers to install itself once more: tap «Продолжить» ("Continue"), then "Update". Your sign-in and settings are kept.
2. If DashTube reports that it did not work, use a computer. Turn on USB debugging on the phone, run these two commands and confirm both windows on the phone:

   ```bash
   adb install -r DashTube-v1.2.apk
   adb shell am start -a android.intent.action.INSTALL_PACKAGE -d content://com.dashtube.apk/app.apk -t application/vnd.android.package-archive -p com.google.android.packageinstaller --grant-read-uri-permission --ez android.intent.extra.NOT_UNKNOWN_SOURCE true --es android.intent.extra.INSTALLER_PACKAGE_NAME com.android.vending
   ```

Repeat this step after every update.

## Features

### YouTube without ads
Works in both apps and is on by default:

- **Ad blocking:** requests to ad servers are not sent, ads are removed before the video starts, and any ad that still appears is skipped at once
- **Clean pages:** ad blocks in the feed and the cards over the end of a video are hidden
- **Sponsored segments** and self-promotion are skipped using the [SponsorBlock](https://sponsor.ajay.app) database. If you go back to a skipped part yourself, it is not skipped again
- **No interruptions:** YouTube does not stop the video to ask whether you are still watching

To turn it off, untick «Без рекламы» ("No ads") in the quality menu, separately in each app. SponsorBlock never receives the video's ID, only the beginning of a hash shared by many videos.

> [!NOTE]
> Ad blocking is against YouTube's terms and may stop working when the site changes. If a video does not open, turn «Без рекламы» off and open it again.

### DashTube
- YouTube feed and search, video page with comments and recommendations
- Clean full-screen player: pause, ±10 seconds, previous and next video, title and timeline
- Mini player: the video keeps playing while you browse the feed
- Sound turns on by itself, although YouTube starts videos muted
- Opens videos shared from other apps (Share → DashTube)

### DashTube Split
<img src="docs/icon-split.png" width="80" align="right" alt="DashTube Split">

- Video list, search and player next to Android Auto's own map: Waze or Google Maps, whichever you opened last
- To send a video from DashTube, press «Рядом с картой» ("Next to the map"), then tap the card at the top of the screen. It continues from the same place
- While driving the picture is hidden, and the sound and the map stay. The video comes back once you are parked
- The controls hide by themselves

On Android 11 to 14 DashTube itself opens this screen. The YouTube feed and full-screen video are available on the phone there.

On Android 15 and newer Android Auto does not always let an app installed from an APK stand next to its own map. Split then shows its own Google or Waze map beside the video, videos in the list are chosen by touch only, the steering wheel buttons may not work, and it closes, sound included, when the car starts to move.

### Video quality
- Auto («Авто») or 240p to 1080p, and higher on screens with a higher resolution
- The button shows the current quality, and your choice is remembered

### Voice search
- Say what to find and pick a video from the results
- Uses the phone's microphone; Google's service recognises the speech

### The car's buttons
In full-screen DashTube:

| Button | In the list | During a video |
|---|---|---|
| Next / previous | moves the frame | another video; double press: ±10 seconds |
| Pause | opens the selected video | play and pause |
| Previous, on the first video | selects the microphone | |
| Back | previous page or exit | closes the menu or full screen |

Next to the map, videos in the list are chosen with the knob or the arrows, and pause, next and previous work during a video.

While other music is playing, the steering wheel buttons control it. Start a video by touch and they switch to DashTube.

---

<sub>Unofficial project, not affiliated with Google or YouTube. Sponsored segment data: [SponsorBlock](https://sponsor.ajay.app), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).</sub>
