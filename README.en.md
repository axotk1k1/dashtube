<div align="center">
<img src="docs/icon.png" width="160" alt="DashTube">

# DashTube

**YouTube on Android Auto: full screen or next to the map**

Version 1.0 · [Русский](README.md)
</div>

DashTube is made up of two apps:

- **DashTube**: feed, search and full-screen video
- **DashTube Split**: video list, search and a player next to the map, controlled with the car's buttons

> [!WARNING]
> Video is for use while parked only. When the car starts to move, Android Auto closes DashTube and both picture and sound stop. DashTube Split hides the picture while driving and keeps the sound playing.

> [!NOTE]
> The apps' own menus and messages are in Russian. The screenshots and the button names below show what to look for.

## Screenshots

| Video next to the map | Full screen |
|---|---|
| <img src="docs/2-split-map.png" alt="DashTube Split: video next to the map"> | <img src="docs/1-fullscreen.png" alt="DashTube: full-screen player"> |
| **List for the car's buttons** | **Quality and ad blocking** |
| <img src="docs/3-split-list.png" alt="DashTube Split: video list with the selection frame"> | <img src="docs/4-quality-noads.png" alt="Quality menu with the ad blocking switch"> |

<sub>Shown in the screenshots: Big Buck Bunny, © Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).</sub>

## Download

- **[DashTube-v1.0.apk](https://github.com/axotk1k1/dashtube/releases/download/v1.0/DashTube-v1.0.apk)**
- **[DashTubeSplit-v1.0.apk](https://github.com/axotk1k1/dashtube/releases/download/v1.0/DashTubeSplit-v1.0.apk)**

SHA-256 checksums are in the [Russian description](README.md#скачать).

Each app also works on its own, but only DashTube has full screen. Both install on Android 11 and newer; DashTube appears on the car screen only with Android 15 or newer. Root is not needed.

> [!TIP]
> Updating? Install both new versions together, over the old ones. If the new Split does not install or shows up as a second icon, uninstall the old one.

### Installation
1. Install both APKs on the phone.
2. In Android Auto's settings tap "Version" 10 times, then open "Developer settings" from the ⋮ menu and turn on "Unknown sources".
3. Open DashTube on the phone and allow the microphone, which voice search needs.
4. Open DashTube Split on the phone and grant its permissions. Speed and location are used to hide the video while driving, notifications are used for the card that opens the video next to the map.
5. Reconnect the phone to the car.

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

- Video list and search in Android Auto's own style: use the knob, the arrows and the select button
- Player next to the map, with its main buttons within reach of the car's controls
- Continue watching from where you stopped
- Similar videos based on the last one watched, even without signing in
- YouTube's cookie question can be answered with the car's buttons
- One button in DashTube sends the video here, and it continues from the same place. Android Auto asks you to tap a card first
- The controls hide by themselves

### Video quality
- Auto («Авто») or 240p to 1080p, and higher on screens with a higher resolution
- The button shows the current quality, and your choice is remembered

### Voice search
- Say what to find and pick a video from the results
- Uses the phone's microphone; Google's service recognises the speech

### Knob, arrows and select
These work in DashTube Split:

| Control | In the list | During a video |
|---|---|---|
| Turn (or up and down on a touchpad) | next or previous video | moves between the player's buttons |
| Select | opens the video | play and pause, unless another button is selected |
| Back | previous screen | back to the list |

In cars with a knob, the arrows switch between areas of the screen, as in Android Auto's own menu. If the player's buttons are hidden, the first press shows them.

In DashTube itself the arrows and the knob do not work: Android Auto passes only Back and the steering wheel buttons to ordinary app screens.

### Steering wheel buttons in DashTube

| Button | In the list | During a video |
|---|---|---|
| Next / previous | moves the frame | another video; double press: ±10 seconds |
| Pause | opens the selected video | play and pause |
| Previous, on the first video | selects the microphone | |
| Back | previous page or exit | closes the menu or full screen |

## Tested on
Pixel 8 and vivo V2419A (Android 16) with the Android Auto emulator (Desktop Head Unit). Not yet tested in a real car.

---

<sub>Unofficial project, not affiliated with Google or YouTube. Sponsored segment data: [SponsorBlock](https://sponsor.ajay.app), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).</sub>
