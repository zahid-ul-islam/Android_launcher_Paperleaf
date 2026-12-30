# Paperleaf

A quiet, hand-drawn, e-ink-inspired Android home screen for the Nothing CMF Phone 1 (and any phone on Android 8.0+).

Paperleaf is an offline launcher with **14 themes**, 224 built-in paper designs, a spinning ring of favorite apps, a five-app tray and twelve widgets. The dropdown and optional lock screen follow the current theme. Android still handles authentication, your full Quick Settings layout and the apps assigned to your lock screen.

| | |
|---|---|
| **APK** | [`Paperleaf-v1.12.1.apk`](Paperleaf-v1.12.1.apk) (2,574,033 bytes, signed release) |
| **Previous release** | [Paperleaf v1.12.0](Paperleaf-v1.12.0.apk) |
| **APK SHA-256** | `EB8FD6C952395456306E999CA9B5552D658D445E754CA7CF3EAC8CB5C4F036AB` |
| **Package** | `com.paperleaf.launcher` |
| **Version** | 1.12.1 (versionCode 14) |
| **SDK** | minSdk 26 · targetSdk 35 · compileSdk 35 |
| **Stack** | Kotlin 2.1.10 · Jetpack Compose (BOM 2025.02.00) · Material 3 · DataStore Preferences |
| **Signing** | v2 scheme, CN=Paperleaf, certificate SHA-256 `d49437a461ab72c7290d442bd94692a8618aacfbd68517a81fff292deb882778` |

The APK ships `arm64-v8a`, `armeabi-v7a`, `x86`, and `x86_64`.

---

## Install on a CMF Phone 1

1. Copy `Paperleaf-v1.12.1.apk` to your phone and open it to install or update Paperleaf. With ADB, run `adb install -r Paperleaf-v1.12.1.apk`.
2. Open **Settings → Apps → Default apps → Home app → Paperleaf**.  
   Alternatively, open Paperleaf and tap **Set as default launcher** in Settings.
3. Press Home and pick **Paperleaf → Always**.
4. Tap **Paperleaf** on Home or swipe down below the status bar. The themed dropdown opens without accessibility access. If you chose Search or Off for swipe down, use the title or change the gesture to Alerts.
5. Open **Paperleaf Settings → Lock & Shade**. Tap **Set up swipe and wake** and enable **Paperleaf Lock & Shade** in Android Accessibility. If already connected, tap **Enable swipe and wake**. The setup button disappears once both switches are on and the service is connected.
6. Start a downward swipe on the thin tab at the top center beside the selfie camera. Either corner remains available for Android’s normal shade. The Paperleaf tile is optional.
7. Lock the phone, then wake it without unlocking. Paperleaf appears automatically on a locked wake when the phone allows it. Check **Themed lock screen** in Lock & Shade for the last wake result. If the service is enabled but disconnected after updating, turn Paperleaf Lock & Shade off and back on in Accessibility.
8. To change Android’s own lock picture, choose **Link lock wallpaper** and confirm. Skip this step to keep your current lock photo.

The app requests the system HOME role on Android 10+ and falls back to the Home-app settings screen on older releases. To go back to Nothing OS, choose **Nothing Launcher** in the same system setting.

> The package and signing certificate match v1.12.0. Install over your existing app to keep your settings. Lock wallpaper sync needs separate confirmation.

---

## What's new in 1.12.1

[See the updated Home widgets](Paperleaf-v1.12.1-Widgets.html)

- Drag a widget up or down on Home. The stack follows your finger immediately and snaps above the clock, below the clock or below favorites when you let go.
- Swipe left or right on the card to browse widgets. Start drawer or dropdown swipes on the surrounding wallpaper.
- The Move button, page dots, hold menu and separate edit links are gone. Tap a note, task list or countdown title to open Widgets.
- For alternative placement controls, tap the grid icon in the top bar. In **Widgets**, choose Top, Middle or Bottom, switch cards on or off, or drag a grip to reorder them.

## What changed in 1.11.0

- **Top swipe across apps** adds a visible 136 × 10 dp pull tab in the top center on unlocked screens. A downward gesture opens the themed panel directly without a tile. The previous experimental top-edge switch maps to this setting. Turn it off to remove the tab.
- **Themed lock screen** checks the primary display and Android’s interactive state together. It waits briefly for the system lock, ignores duplicate signals and dismisses on unlock or screen off.
- **Swipe and wake** sets up both features in one step on a connected service. Both switches can still be changed separately.

## What changed in 1.10.0

[Preview the lock screen and both control pages in all 14 themes](Paperleaf-v1.10.0-Previews.html). These are simulated Android 14 renders at 720 × 1600.

- The two-page dropdown places Wi-Fi, mobile data and Bluetooth first. Swipe horizontally or use the two page markers. A Quick Settings tile opens the same panel from other apps, independently of Accessibility.
- A themed clock card, private notification count and camera, unlock and device shortcuts sit over the lock background. The clock adapts to narrow screens.
- Optional wallpaper sync updates the actual system lock image while preserving the Home image. Choosing a new lock picture in Android stops sync. Android keeps control of its system controls, authentication and fingerprint prompt.

## What's new in 1.9.0

- The dropdown slides down from the top. The clock, colors, type and controls on both screens follow the active theme.
- Home opens the dropdown independently of Accessibility. Settings shows the live connection and reports when the phone detects a wake but the themed screen fails to appear.
- Tap **All tiles** for the phone’s configured Android controls or **Shortcuts** to reveal the phone’s lock screen apps. Unlocking stays with Android.
- Notification cards are optional. Message text stays hidden on the themed lock screen.

## What changed in 1.8.0

- **Your own Quick Settings.** Pull down from the top edge to open the Android shade. Expand it to see the tiles you configured, including mobile data, Wi-Fi and Bluetooth where available.
- **Your lock screen.** The phone’s existing shortcuts, apps and notification privacy settings are visible. Paperleaf no longer covers the keyguard or asks for notification access.
- **Personal wallpaper.** Long-press an empty patch of home to open Theme Studio. Select **My phone → My photos** or **Wallpapers** and choose **Home screen** or **Both** in Android’s picker. Changing a theme keeps your personal background.
- **Gesture choices.** Swipe up for the app drawer. The old swipe-down Search default becomes Alerts. Choose **Settings → Gestures** to switch to Tiles, Search or Off. An existing Off selection is preserved.

---

## What's new in 1.7.0

- **Quick launch**. Search by name, package or initials. Try `gm` for Google Maps or `yt` for YouTube. Search also understands common Latin accents and spacing variations. When there is one match or a unique exact name, the keyboard's **Go** button opens the named app. You can also choose **Settings → Gestures → Double-tap on home → Search**.
- **Home placement preview**. Hold and drag an app in the drawer to see the home page and the nearest free slot. Release to place it. The preview accounts for the status bar, navigation bar and icon size.
- **Recent apps**. Choose **Recent → bin → Clear list** to clear Paperleaf's launch history. This leaves installed apps and favorites alone.
- **Less background work**. Paperleaf avoids repeated app scans on most returns home, draws the home wallpaper once, moves ring icons without rebuilding them on each frame and pauses the clock while the launcher is stopped.
- **Privacy and recovery**. The locked dropdown hides notification text and dismissal actions. Notification cards stay in memory. A failed app scan keeps the last working list, with a retry option if no apps loaded. Restore rejects oversized documents and skips malformed app entries.

---

## What's new in 1.6.0

- **Add favorites and tray apps right on the home screen** — remove a favorite from the ring or an app from the bottom tray and a **+** slot appears in its place on the home screen. Tap it and an in-home app picker slides up over the page (no trip to Settings or the editors): search installed apps, tap the **+** beside an app to add it straight to that ring or tray slot, and keep picking — the picker stays open and updates its counter (`7 of 8 around Pip`, `4 of 5 in the bottom tray`). At the limit it shows a short note and a **Manage favorite ring** / **Manage bottom tray** shortcut. On the ring, the **+** sits on the same orbit as the favorites, spins with the ring, and appears even on an empty ring (*Tap + to pick your first favorite*). On the tray, the **+** is the last tray tile (or the only tile when the tray is emptied). Back, the scrim, or the close button dismisses the picker.
- **Paperleaf lock screen (optional, off by default)** — with the optional accessibility service on, Paperleaf draws its own lock screen over the system keyguard in your active theme's wallpaper, clock and fonts. It offers three controls that work **without unlocking**: **sound mode** (cycles Sound on → Vibrate → Silent → Sound on), **flashlight** (real torch on/off, no camera permission), and **camera** (opens the phone's secure lock-screen camera first). Swipe down or tap the notification pill for the Paperleaf dropdown right on the lock screen. **Unlock** hands over to Android's own PIN, pattern, password or fingerprint prompt — Paperleaf never replaces or stores your unlock credential, and the veil closes the instant the phone is unlocked or the screen turns off.
- **Paperleaf dropdown (optional, off by default)** — while the accessibility service is on, pulling down the system notification shade folds it away and opens a translucent Paperleaf sheet in its place over whatever app is showing. It has three paper quick tiles (**Sound mode**, **Flashlight**, **Wi-Fi**) and, with optional notification access, lists your notifications as hand-drawn paper cards: two-letter app seal, app name, relative time (`now`, `5m`, `3h`, or date), headline and detail. Tap a card to open it (the dropdown closes), tap **×** to dismiss that notification, or tap the bin to clear the cards currently shown. Without notification access it shows a short explanation and an **Open notification access** button; with none it shows *All quiet*.
- **Settings → Lock & Shade** — a new section with live access status for **Accessibility service**, **Notification access**, and **Sound mode access** (Do Not Disturb access), **Paper lock screen** and **Paperleaf dropdown** toggles (with an inline warning if the accessibility service is off), and **Preview lock screen** / **Preview dropdown** buttons that open the real screens without enabling anything. Setup is three taps: open Settings → Lock & Shade, tap **Open** next to Accessibility service and switch on **Paperleaf Lock & Shade**, then turn on the toggles you want.
- **Honest limits**: Android does not let a third-party app replace the real keyguard or System UI shade. The Paperleaf lock screen is a full-screen veil drawn *over* the still-locked keyguard, and the dropdown is a separate window that replaces the shade after the system's shade starts to open. If you switch the accessibility service off, both features stop and your phone's stock lock screen and shade return. See [Paperleaf lock screen & dropdown](#paperleaf-lock-screen--dropdown) for the full behaviour and platform caveats.

---

## What's new in 1.5.0

- **Aligned home grid** — page apps no longer float at arbitrary coordinates. Every page app sits on a 4-column × 6-row paper grid, and a lifted app snaps to the nearest free slot when you let go. While you drag, a soft outlined **Aligned drop slot** highlights where the app will land. Old free-form placements are snapped on first load, and the launcher keeps at most 24 placed apps.
- **Recent apps in the drawer** — the app drawer now has **All apps / Recent / Favorites** filter chips. **Recent** lists the apps you launched from Paperleaf, newest first (up to 12, no duplicates), keeps that order instead of sorting A–Z, hides the alphabet rail, and shows an empty state with a **Show all apps** button until you open something.
- **Recognizable shared icons** — apps that used to share the same generic glyph now carry a two-letter monogram or a corner badge drawn on the icon plate, so a screen full of similar apps is easy to scan. New glyphs cover Instagram, Telegram, X, LinkedIn, video, Drive, Meet, and Messenger; unknown apps get a full two-letter seal. Signature icons (Phone, Settings, Calculator, Play Store) stay clean without a badge.
- **Drag from the drawer straight onto the page** — long-press an app in the app drawer, drag it over the home page, and release. The drawer closes and the app lands on the nearest free grid slot to where you dropped it; an already-placed app moves to that slot. No option sheet is shown for placement. Holding an app still and releasing still opens the tap-and-hold sheet (Open app, App info, Add/Remove favorite); the old **Place anywhere on home page** button is gone.

---

## What's new in 1.4.0

- **Phone icon overflow fix** — the PHONE glyph (and WhatsApp's phone glyph) are now drawn with the correct pivot, so they stay inside their icon plate in the theme previews and app icons.
- **Place apps anywhere on the home page** — up to 24 apps can be placed freely on the home page (saved in preferences and backups). Tap an app to launch it; hold it and drag it to any spot; hold it without dragging to open the remove confirmation.
- **Hold to lift any app** — ring favorites, tray apps, and page apps can be held and dragged: a ring or tray app is removed from that source and added as a page app at the drop spot.
- **App drawer placement action** — long-press any app in the drawer to add it to the home page, or see that it is already placed.

---

## What's new in 1.3.0

- **Editable bottom tray** — the five-slot tray is now yours. Add any installed app, reorder with up/down arrows, remove apps, or reset to the everyday basics. It is saved in preferences (empty tray included), survives relaunches, and is included in backups.
- **Hold-tap to remove anything** — long-press a tray app, a favorite on the ring, or a widget card on the home page to get a small confirmation dialog with one-tap **Remove**. Each dialog also offers a shortcut: **Open tray editor**, **Rearrange ring instead**, or **All widget settings**.
- **Four new themes and 64 new wallpapers** — **Steel Works** (workshop cream, graphite blue, safety orange), **Blueprint** (drafting blue with chalk gridlines), **Carbon** (matte black with signal green), and **Overland** (khaki canvas, pine green, trail orange). Each has its own clock, calendar style, icon ornament, mascot outfit, paper texture, and 16 named wallpapers. See [Themes](#themes-14).

---

## What is inside

### Home screen
- The active Android wallpaper appears by default. Theme Studio also offers 16 built-in paper designs per theme.
- **Spinning circular favorite ring** holding up to 8 apps:
  - Drag clockwise or counter-clockwise **around the ring** (start on or right beside an icon) to spin it. The ring follows your finger, coasts with friction if you flick it, then a soft spring clicks it onto the nearest icon slot.
  - A light haptic tick fires for every slot crossed, and a faint dashed orbit marks the ring.
  - A straight-up or straight-down swipe from an icon is still left for the drawer/search gestures; a spin gesture on the left or right side never opens the drawer by accident.
  - **Tap** an icon to launch it. **Long-press** a favorite to open the remove dialog: **Remove** takes it off the ring, **Keep** leaves it, and **Rearrange ring instead** enters edit mode (rotation pauses and snaps to the nearest slot, tap two apps to swap, tap **−** to remove, then **Done**). The full **Favorites** manager in Settings can also reorder, add, and remove apps.
  - **+ slot on the ring** — whenever the ring holds fewer than 8 favorites (and the app list has loaded) a **+ Add app** bubble sits in the next slot on the same orbit. It spins with the ring, has no drag or remove handle, and tapping it opens the in-home **Add to your ring** picker: search or scroll every installed app not already on the ring, tap **+** to add one without closing the picker, and see the ring fill up (`7 of 8 around Pip`). At 8 of 8 the sheet explains *Your ring holds 8 apps. Remove one from the ring, then add another here.* and offers **Manage favorite ring**. With an empty ring the bubble is shown on its own with *Tap + to pick your first favorite*.
  - **Hold and drag** a favorite to move it onto the page; a drag moves it off the ring and snaps it to the nearest free grid slot.
  - Rotation is a per-visit fidget state: opening Settings or Theme Studio, changing the number of favorites, or restarting resets the ring to its canonical order.
- Theme clock (digital or analog depending on the theme), with the widget deck tucked just beneath the ring.
- **Paper widget deck** — swipe left or right across the cards. A fresh page starts with **Month calendar, Battery, World clock, and Daily quote**. Up to twelve widgets can be switched on from the **Widgets** manager (grid button in the top bar or Settings → Home widgets).
  - **Drag up or down** on the card to place the stack. Use **Widgets** to remove a card. Calendar arrows, to-do rows and water drops still accept quick taps.
- **Editable five-app tray** — a rounded paper tray at the bottom of the page, above the *swipe up for all apps* hint. See [Five-app tray](#five-app-tray).
- **Aligned page apps** up to 24 on a 4×6 grid: tap to launch, hold and drag to snap to another free slot, hold and release to remove.
- Top-bar quick buttons for **Widgets**, **Theme studio**, and **Settings**.
- Adaptive layout: when the usable height is under 960 dp the analog clock (136 dp), ring radius, and spacings tighten so the clock, ring, deck, tray, and hint all fit; under 840 dp they tighten a little further (112 dp clock, smaller ring band).
- Gestures (all configurable in Settings):
  - **Swipe up** — open app drawer (default) or app search.
  - **Swipe down** opens the themed dropdown for Alerts or Tiles. With Themed dropdown off, those gestures ask the accessibility service to open the matching Android panel. Search and Off keep their own behavior.
  - **Double tap** — off (default), open drawer, open Theme studio, or open search.

### Paper widgets (12)
Every widget is drawn with the same palette, fonts, and hand-drawn glyphs as the active theme, on a paper card finished with a washi-tape strip and a small title badge.

| # | Widget | What it shows | Live on the home card |
|---|--------|---------------|-----------------------|
| 1 | **Month calendar** | Compact month grid with today circled; Monday or Sunday week start | ‹ › buttons flip to any month |
| 2 | **Battery** | Charge ring, charging state, temperature | Refreshes from the system battery broadcast |
| 3 | **World clock** | Six cities and their local times | Updates with the clock |
| 4 | **Sticky note** | Handwritten note on ruled paper (up to 280 characters) | Tap the title to open the Widgets manager |
| 5 | **To-do list** | Up to 10 tasks (80 characters each) with tick boxes and an `N / M` counter; shows the first four on the card | Tap a row to tick/untick; Tap the title to open the Widgets manager |
| 6 | **Daily quote** | One quiet line chosen from the date | — |
| 7 | **Day rhythm** | Percent of today, this week, this month, and this year elapsed | — |
| 8 | **Water tracker** | Eight drops for the day with `N / 8` and a gentle prompt | Tap a drop to fill up to it; tap the last filled drop to empty it |
| 9 | **Storage & memory** | Two rings: used/free phone storage and memory use | Reads the system storage and memory stats on-device and refreshes every 30 s |
| 10 | **Countdown** | Days until (or since) a date, with an optional label (32 characters) | Tap the title to open the Widgets manager (label + date picker) |
| 11 | **Pip's postcard** | A dated little hello from Pip in the current theme | — |
| 12 | **Wallpaper print** | A framed miniature of the active theme and wallpaper with its name | — |

- A fresh install (and **Reset theme settings**) starts with the four-card deck: **Month calendar, Battery, World clock, Daily quote**. Switching the calendar off removes that card; switching it back on appends it to the end of the deck. **Reset theme settings** keeps your note, tasks, water count, and countdown (and your favorites and tray); **Reset everything** clears them too.
- **Widgets manager** (top-bar grid button, or Settings → Home widgets):
  - lets you select the stack position, rearrange enabled cards with a grip or the arrow buttons, and turn off individual cards
  - opens inline editors for the Sticky note, To-do list, Water tracker, and Countdown (label field + **Pick a date** paper calendar dialog, plus a clear action), and offers **Reset water**;
  - has an **Add more widgets** gallery for every widget not currently on the page;
  - shows an empty state (*Your page is clear.* / **Add a widget**) if you switch every card off;
  - includes a note that widgets are drawn on the phone, never use the internet, and that notes, tasks, water, and the countdown are saved with launcher settings and included in backups.
- Widget content limits: note 280 characters; up to 10 to-do tasks of 80 characters each; water is 0–8 drops and resets automatically on a new day; countdown label 32 characters with an ISO date.
- Storage & memory and Battery are read locally through standard Android APIs; no permission is requested. There is deliberately **no weather widget** because Paperleaf has no internet permission and will not show invented weather.

### Five-app tray
- A rounded paper tray fixed at the bottom of the home page (above the *swipe up for all apps* hint) holding up to **five** apps, each drawn as a 40 dp themed icon with a bold label. Tap one to launch it.
- **Seeded once with basics** — the first time the app list loads, the tray is filled using the old automatic rule:
  1. Pick the first installed app of each kind in this order: **Phone, Messages, Browser, Camera, Clock, Gallery, Settings, Contacts, Calendar, Music, Files, Notes**.
  2. If some of those kinds are missing or duplicate the same app, fill the remaining slots with other launchable apps in drawer order, so the tray stays full when at least five apps exist.
  On a typical CMF Phone 1 this lands on Phone, Messages, Browser, Camera, and Clock. On an emulator the tray shows the closest available mix (for example Chrome, Camera, Clock, Gallery, Contacts).
- **Editable** —
  - **+ tile on the home tray** — whenever the tray holds fewer than five apps, a **+ Add app** tile sits at the end of the tray (when the tray is empty it is the only tile). Tapping it opens the in-home **Add to your tray** picker right over the home page: search or scroll installed apps not already in the tray, tap **+** to add straight into the tray, and keep adding without leaving the page (`4 of 5 in the bottom tray`). At 5 of 5 the picker shows *Your tray holds 5 apps. Remove one from the tray, then add another here.* with a **Manage bottom tray** shortcut. Scrim, close button, or Back dismisses it.
  - The full **Home tray** editor opens from Settings → **Home tray** → **Manage tray**, or by long-pressing any tray app and choosing **Open tray editor**. There you can:
  - add any installed app not already in the tray (with search), up to 5;
  - move apps earlier/later in left-to-right order;
  - remove an app from the tray;
  - **Reset to everyday basics** (available whenever the tray is non-empty or empty);
  - see an empty-state card when the tray is empty. The home tray then shows a single **+ Add app** tile.
- **Hold-tap to remove** — long-press a tray app on the home screen for the *Remove from your tray?* dialog (**Remove**, **Keep**, or **Open tray editor**). Removing it leaves a **+** tile in the tray, ready to add a replacement from the in-home picker.
- **Hold and drag** a tray app to move it onto the page; a drag moves it off the tray and snaps it to the nearest free grid slot.
- **Saved** — the tray (exact package order, including a deliberately empty tray) is stored in DataStore (`tray_apps_json`, `tray_initialized`), survives relaunches, skips apps that have since been uninstalled, and is included in JSON backups.

### Free page apps

- Up to **24** apps can be placed on the home page, always on the **4-column × 6-row** alignment grid (column centres at 0.14 / 0.38 / 0.62 / 0.86 across, row centres at 0.17 / 0.31 / 0.45 / 0.59 / 0.73 / 0.87 down). Each entry stores the app package plus grid `x` and `y` coordinates, so placed apps always line up and stay fully on screen.
- **Tap** an app to launch it.
- **Hold** an app and **drag** it to move it; the lifted icon follows your finger while an outlined **Aligned drop slot** marks the nearest free slot underneath. Release and the app snaps there — it never lands at a free-floating position. Dropping over an occupied slot picks the closest free one, and an app dropped back near its own slot stays put.
- **Hold** an app without dragging and release it to open a removal confirmation.
- A ring favorite or tray app can be dragged onto the page: it is removed from its source and snaps to the nearest free grid slot to the drop point.
- In the app drawer, **hold and drag** any app over the home page; the drawer closes and the app snaps directly onto the nearest free grid slot to your release point. If the app was already on the page, it moves to that spot instead. No option sheet is shown for this gesture.
- Legacy placements from 1.4.0 (free normalized `x`/`y`) are snapped to the nearest free slot on load, deduplicated, and capped at 24.

### Wallpapers — 16 per theme, 224 in total
- Each theme has a set of 16 named, seeded wallpapers built from **eight layouts**:
  1. Ruled notebook
  2. Dotted trail
  3. Margin doodle
  4. Repeating pattern
  5. **Centre hero** — a large framed motif with orbital rings and washi tape
  6. **Corner postcard** — stamp, postmark, hand-drawn frame and address rules
  7. **Diagonal washi** — stitched tape bands, dotted ribbon and drifting motifs
  8. **Confetti scatter** — loose, tilted motif stamps and stars
- The second set of eight reuses the layouts with a fresh seed and a mirrored composition, so every wallpaper in a theme looks different while keeping the first eight layouts in their original order.
- The first four wallpapers of every theme are the original 1.0.0 wallpapers, untouched. Backup indexes from older versions therefore restore to the same art.
- All wallpapers are painted from the active theme palette at any size: home canvas, 16 live thumbnails, theme preview cards, or a full-resolution system wallpaper bitmap.

### App drawer and search
- Lists every launchable app and excludes Paperleaf itself.
- Choose four or five columns, A–Z or Z–A sorting, and a filter from **All apps**, **Recent** and **Favorites**.
  - **Recent** lists apps you have launched from Paperleaf, newest first, de-duplicated and capped at 12. It keeps recency order rather than the A–Z sort, hides the alphabet index rail, and shows *0 recent apps · newest first* with a **No recent apps yet** card and **Show all apps** button when empty. Launching the same app again moves it back to the top.
  - **Favorites** shows installed ring favorites and their count. The bin on **Recent** clears the entire list after confirmation.
- **Icons you can tell apart** — Paperleaf draws every icon itself. Signature kinds keep their clean glyph (Phone, Settings, Calculator, Play Store); other apps get a deterministic two-letter corner badge (for example `CH` on Chrome, `WA` on WhatsApp, `YT` on YouTube, `CA` on Camera) and a slightly smaller glyph so the mark stays readable. Apps that do not match a known kind get a full two-letter monogram seal (for example `HO` on a home app with no glyph yet) instead of a generic identical icon. The badge and monogram are derived from the app label and package, so they are stable across launches.
- Search matches app names, initials and packages. Exact names and prefixes come first. Recent results keep their original launch order. The search gesture opens the keyboard.
- **Tap** an app to open it. **Long-press and hold still**, then release, for the action sheet: **Open app**, **App info** (system details screen), and **Add to favorites / Remove from favorites**; if the search keyboard is open it is dismissed first. The sheet no longer has a place-on-home button — instead it shows a short hold-and-drag tip.
- **Long-press and drag** an app out of the drawer onto the home page to place it directly (see [Free page apps](#free-page-apps)).

### Home and lock wallpaper

Choose **My phone** in Theme Studio or **Settings → Theme & wallpaper** to show your current photo or live wallpaper. **My photos** hands the chosen picture to Android for preview and cropping. If a compatible cropper is unavailable, use the phone’s wallpaper picker. **Wallpapers** opens that picker directly.

Choose **Paperleaf** to select a built-in design for the launcher. The **Lock screen**, **Home**, and **Both** buttons also apply that design through Android. Paperleaf compares the device’s home wallpaper ID on return and on wallpaper-change broadcasts. A new home wallpaper restores My phone automatically. A lock-only change leaves your paper background in place.

**Link lock wallpaper** replaces the current lock picture with the selected paper after confirmation. The launcher compares the saved lock wallpaper ID with Android’s current ID before each automatic write. Theme, appearance and paper changes update the linked lock picture. Stop sync to leave the last image in place. The sync ID and artwork key are device-local and excluded from backup.

### Notifications and lock screen

Paperleaf controls follow the reference layout with fixed shortcuts. The navigation buttons open the matching Android panel, settings screen or installed app. Brightness opens Android display settings. The torch changes directly when the camera is available. **All tiles** uses the connected service to open Android’s Quick Settings with the full configured layout. Notification access is optional for unlocked cards.

The top tab is a small Accessibility overlay that receives its own swipes. No System UI event is needed. It is removed on sleep, when the Paperleaf panel opens and when the service disconnects. It is hidden on the locked screen. Android or the device manufacturer can limit overlay visibility, gesture delivery and background launches. Use the Home title as a fallback. The Quick Settings tile remains optional.

The optional lock screen appears over the Android keyguard on a locked wake. Swipe down on it for the private dropdown. Tap **Shortcuts** or Back to see the apps you configured in the system. Swipe up or tap **Unlock** for Android authentication. A fast face or fingerprint unlock can skip the themed screen.

### Themes (14)
Each theme changes the palette, typography pairing, icon skin, clock face, calendar style, paper texture, mascot, and wallpaper motif. Every theme has **16 wallpapers**, and there is no hard-coded color outside the theme palette.

| # | Theme | Mood | Clock | Motif |
|---|-------|------|-------|-------|
| 1 | **Classic Paper** | Warm white, pencil black, a little red | Digital | Paper doodles |
| 2 | **Graphite Ink** | Charcoal, soft graphite, chalk white | Digital | Ink lines |
| 3 | **Forest Journal** | Soft green, cream, terracotta | Analog | Botanical |
| 4 | **Ocean Notes** | Muted blue, navy, sea-salt white | Digital | Tidal |
| 5 | **Sunset Sketch** | Warm orange, peach, cream | Digital | Dusk |
| 6 | **Lavender Paper** | Soft lilac, plum, rose | Digital | Dream |
| 7 | **Retro Notebook** | Vintage yellow, coffee brown, tomato red | Digital | Retro |
| 8 | **Cherry Blossom** | Soft pink, cream, deep rose | Analog | Blossom |
| 9 | **Midnight Ink** | Deep black, silver, moonlit steel | Digital | Night |
| 10 | **Mint Sketch** | Fresh mint, charcoal, coral | Analog | Garden |
| 11 | **Steel Works** | Graphite, safety orange and workshop cream | Digital (workshop rule) | Steel: cog, hex nut, ruler, wrench |
| 12 | **Blueprint** | Deep drafting blue with crisp chalk lines | Digital (drafting grid) | Blueprint: drafting compass, grid, swing arc |
| 13 | **Carbon** | Matte carbon, gunmetal and signal green | Digital (segmented bars) | Carbon: woven hex cells, chevrons |
| 14 | **Overland** | Khaki canvas, pine green and trail orange | Analog (field watch) | Topo: contour rings, peak, pocket compass |

- The four 1.3.0 themes each have a matching mascot outfit (hard hat, drafting goggles, tech visor, ranger hat), icon ornament (rivets + hazard mark, drafting grid + registration brackets, circuit traces + lit pads, compass rose), calendar style (stamped mono header, drafting border, segmented badge, trail diamond for today), paper texture, and wallpaper motif.
- **Appearance override** — `Theme` (default), `Light`, or `Dark`. Light/Dark keeps the active theme's accent and identity while forcing a light or dark palette across all fourteen themes.
- Wallpaper choices are remembered **per theme**.
- Changing the Android home wallpaper switches Paperleaf back to My phone. Changing the lock wallpaper independently stops lock wallpaper sync.

### Theme Studio
- Live preview cards for all fourteen themes.
- One-tap apply; the whole UI re-skins immediately.
- Choose **My phone** to keep your own picture or **Paperleaf** for a strip of 16 designs.
- The paper strip includes **Lock screen / Home / Both** buttons.
- **Reset theme settings** (with confirmation) restores Classic Paper, clears all wallpaper picks, resets clock override, week start, and appearance, and puts the home widget deck back to its four starting cards. Favorites, tray, and widget content (note, tasks, water, countdown) are kept.

### Settings
- Default-launcher status and request button.
- **Lock & Shade** includes both previews, three feature switches on supported devices, connection feedback and access settings.
- Theme summary (opens Theme Studio) and wallpaper section with the 16-thumbnail strip and the same lock/home/both row.
- Favorite ring manager: add up to 8, remove, move earlier/later, reorder.
- **Home tray** section: shows how many of the 5 tray slots are filled and opens the tray editor.
- **Home widgets** section: shows how many of the 12 widgets are on your page and opens the **Widgets** manager.
- Icon size **S / M / L**.
- Drawer grid **4 / 5 columns**.
- **Clock & calendar** section: clock style **Theme / Digital / Analog**; **Show calendar** toggle (adds or removes the Month calendar card from the home widget deck, kept in sync with the Widgets manager); first day of the week **Monday / Sunday** (used by the Month calendar and Day rhythm widgets).
- Appearance **Theme / Light / Dark**.
- Gesture customization for swipe up, swipe down, and double tap.
- **Backup to JSON** and **Restore from JSON** through Android's Storage Access Framework (no storage permission required).
- **Reset everything** with confirmation (also clears widget content and restores the default deck; favorites and tray are re-seeded with their defaults on the next load).
- The About row displays the installed version automatically.
- Privacy line: preferences never leave the phone unless you export a backup file yourself.

### Backup format
A versioned UTF-8 JSON document written through the system file picker. It contains preferences (theme, wallpaper map, favorites, **tray apps and tray flag**, **home apps**, **recent apps**, layout, gestures, appearance, and the wallpaper source preference) plus the widget deck (`widgetOrder`: an array of widget names such as `CALENDAR`, `BATTERY`, `WORLD_CLOCK`, `STICKY_NOTE`, `TODO`, `QUOTE`, `DAY_PROGRESS`, `WATER`, `STORAGE`, `COUNTDOWN`, `PIP`, `WALLPAPER`) and widget content (`noteText`, `todoItems` as `{text, done}` objects, `waterCount`, `waterDate`, `countdownLabel`, `countdownDate`). It never contains app data. The backup format string stays `paperleaf-backup` version 1; all tray, recent, and widget fields are optional, so older backups restore cleanly:
- a backup saved before 1.3.0 has no `trayApps` / `trayInitialized` / `homeApps` / `recentApps` fields, so the restored launcher seeds the everyday basics once (the same as a fresh install);
- a deliberately emptied tray is saved with `"trayApps": []` and `"trayInitialized": true`, and restores empty;
- a backup taken before the tray was ever edited snapshots the effective basics it was showing;
- a backup from 1.4.0 includes `homeApps` (array of `{package,x,y}`), so page placements restore; older backups have no `homeApps` and restore no page apps;
- Backups from 1.5.0 and later can restore recent apps. Version 1.9.0 saves the three new panel preferences. Older lock and shade flags are ignored. System access grants, notifications, personal pictures and device wallpaper IDs are never exported.

Restore checks the format and version, rejects unknown themes and documents longer than 262,144 characters, uses defaults for unknown options, ignores unknown or duplicate widget names, keeps only string entries for tray/favorite/recent package names (trimming, dropping blanks, de-duplicating, recents capped at 12), trims and snaps home apps to free grid slots (capped at 24), caps the tray at 5, and favorites at 8, clamps wallpaper indexes to each theme's 16 entries, trims note/task/label lengths, caps tasks at 10 and drops empty ones, accepts only valid ISO dates, and bounds water count to 0–8 (zero without a valid date). It reports the reason in an on-screen message if the file is unreadable, malformed, or an unsupported backup version. Android cloud backup and device-to-device transfer are excluded in `backup_rules.xml` / `data_extraction_rules.xml`, so manual JSON export is the only path off the device.

### On-device storage
The tray order and flag are stored in DataStore (`tray_apps_json`, `tray_initialized`). The aligned page apps are stored in DataStore (`home_apps_json`, grid-snapped on every load). Recent apps are stored in DataStore (`recent_apps_json`, most-recent-first, at most 12). Widget deck order and content are stored in the same preferences file (`widget_order_json`, `widget_note_text`, `widget_todo_items_json`, `widget_water_count`, `widget_water_date`, `widget_countdown_label`, `widget_countdown_date`). Water count is tied to its date and starts at zero the next day. The legacy `show_calendar` key is kept in sync with whether Month calendar is in the deck. The wallpaper source and local comparison ID are stored as `use_phone_wallpaper` and `paper_baseline_id`.

---

## Privacy and permissions

Paperleaf declares `android.permission.SET_WALLPAPER` for applying built-in art and the AndroidX app-specific receiver permission. There is no internet, storage or Do Not Disturb permission. Photo selection grants access only to the chosen image. Android displays the phone wallpaper behind the launcher window.

The optional accessibility service has no window content access and subscribes to no app events. It observes the default display and system wake broadcasts. Only the visible tab receives its own touch gestures. The service opens Android panels on explicit request. Android package queries cover launcher activities, home activities and the wallpaper cropper.

The optional notification listener holds active cards and their tap actions in memory. Disconnecting the listener clears the cards. The locked dropdown hides message content and disables notification actions.

---

## Project layout

```
paperleaf/
├─ app/src/main/java/com/paperleaf/launcher/
│  ├─ MainActivity.kt, LauncherViewModel.kt
│  ├─ apps/        App list, classifier, default favorites, DockApps (five-app tray choose/resolve)
│  ├─ data/        DataStore preferences, repository, widget models, JSON backup codec, home picker rules
│  ├─ lock/        Panel activities, accessibility service, notification cards and controls
│  ├─ theme/       Palette, theme models, catalog (16 wallpapers/theme), Compose theme
│  ├─ wallpaper/   SystemWallpaper — off-screen render + WallpaperManager apply
│  └─ ui/
│     ├─ LauncherRoot.kt
│     ├─ components/  Wallpaper, icons, clock, calendar, widgets (12 cards), mascot, controls, glyphs
│     ├─ screens/     Home (deck + ring/tray "+" pickers + tray + hold-to-remove), Tray, AppDrawer, Widgets, Favorites, ThemeStudio, Settings, WallpaperUi
│     └─ veil/        Themed dropdown and lock screen
├─ app/src/main/res/font/   16 static TTF instances (4 families)
├─ app/src/main/res/xml/    accessibility_service_config.xml, backup rules
├─ app/src/test/            JVM tests
├─ app/src/panelTest/       Optional Robolectric and Compose tests
├─ keystore/paperleaf.jks   Release keystore (see Signing)
├─ licenses/                SIL OFL 1.1 texts for the four font families
├─ tools/instance_fonts.py  Regenerates static fonts from variable sources
├─ Paperleaf-v1.12.1.apk     Signed release APK
└─ README.md
```

### Fonts
- **Fredoka** — friendly geometric display face (light/regular/semibold/bold).
- **Fraunces** — soft editorial serif for titles (light/regular/semibold/bold), also used for the Overland clock/header.
- **Caveat** — handwritten accents and mascot notes (regular/semibold/bold).
- **Nunito** — rounded body and UI face (regular/medium/semibold/bold/extrabold).
- System **monospace** is used for the tech/workshop themes' clocks, calendar numbers, and captions (Graphite Ink, Midnight Ink, Steel Works, Blueprint, Carbon).

All four bundled families are SIL Open Font License 1.1 typefaces; license texts are in `licenses/`. The shipped files are **static instances per weight**, generated from the OFL variable fonts with `tools/instance_fonts.py` (Fredoka `wdth=100`, Fraunces `opsz=9, SOFT=0, WONK=1`, explicit `wght` per file). This avoids Android font engines that ignore live `FontVariation` axes and silently fall back to Light 300.

Regenerate the 16 files with `fonttools` installed:

```powershell
python tools/instance_fonts.py <folder-with-variable-fonts> app/src/main/res/font
```

The source folder must contain `caveat.ttf`, `fraunces.ttf`, `fredoka.ttf`, and `nunito.ttf` variable fonts. The generated files are already checked into `app/src/main/res/font/`.

---

## Build from source

Requirements: JDK 17 and the Android SDK with platform 35 and build-tools (the wrapper uses Gradle 8.13 and AGP 8.9.1). Point `local.properties` at your SDK (`sdk.dir=...`).

```powershell
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot"
.\gradlew.bat --no-daemon :app:testDebugUnitTest :app:lintRelease :app:assembleRelease
```

The signed APK is written to `app/build/outputs/apk/release/app-release.apk`.

Run the simulated Android 14 panel tests separately with the optional dependencies enabled.

```powershell
.\gradlew.bat -PpanelTests :app:testDebugUnitTest --tests "*ThemedPanelTest" --tests "*HomeDropdownTest" --tests "*WakeServiceTest" --tests "*PanelRenderTest" --tests "*WidgetMoveTest"
```

### Building inside OneDrive

OneDrive sync intermittently locks files under `app/build`, which makes Gradle fail while merging resources or packaging. Build outputs are therefore redirected outside OneDrive with an init script, `$env:TEMP\paperleaf-build.init.gradle`:

```groovy
// Build outside OneDrive to avoid file-lock contention while syncing.
allprojects { p ->
    p.layout.buildDirectory.set(new File(System.getProperty("java.io.tmpdir"), "paperleaf-build/" + p.name))
}
```

Run the build from `paperleaf/`:

```powershell
$env:JAVA_HOME = "C:\Program Files\Microsoft\jdk-17.0.21.103-hotspot"
.\gradlew.bat --no-daemon --init-script "$env:TEMP\paperleaf-build.init.gradle" :app:testDebugUnitTest :app:lintRelease :app:assembleRelease
```

With the init script, copy `$env:TEMP\paperleaf-build\app\outputs\apk\release\app-release.apk` to `Paperleaf-v1.12.1.apk` after the build succeeds.

### Signing

`app/build.gradle.kts` signs the release build with `keystore/paperleaf.jks` (RSA 2048, validity 10,000 days, `CN=Paperleaf`).

Keep this keystore to ship updates that Android will install over 1.0.0–1.6.0; losing it means a new package signature and a fresh install. The same certificate is used for every build of the APK listed above:

```
V2 Signer: certificate DN: CN=Paperleaf, OU=Paperleaf, O=Paperleaf, L=Local, ST=Local, C=IN
V2 Signer: certificate SHA-256 digest: d49437a461ab72c7290d442bd94692a8618aacfbd68517a81fff292deb882778
```

Keep the keystore and signing credentials private. This README contains only public certificate details.

---

## Verification and known limits

### Automated checks for 1.12.1

- Both debug and release passed all 113 JVM tests, including drop positions, backup round trips and legacy fallback.
- Twenty-one simulated Android 14 tests passed. These cover direct widget drags, dragging from a calendar arrow or note title, cancellation, horizontal browsing, drawer swipes, calendar and water controls, individual reordering and long-list scrolling. The panel tests also render every theme and check the swipe and wake features.
- Release lint reported zero errors and six warnings about the target SDK, activity orientation and resizing, and a redundant resource qualifier.
- The signed APK passed archive integrity, 16 KiB ZIP alignment and v2 signature checks. The signer matches v1.12.0. The lock screen and preview are separate private activities.
- No physical phone was connected. The tests simulate Android events and view input. System gesture priority, actual window placement and background launch behavior still need verification on the target phone.

### Runtime smoke test (1.6.0)
Exercised on **BlueStacks Pie64 (Android 9 / API 28)** over adb at 900×1440 @ 240 dpi (600×960 dp), first with the debug build and then with the signed release APK. BlueStacks has its keyguard disabled (`locksettings get-disabled` = `true`) and no flashlight hardware, so the real lock trigger, real unlock prompt, torch hardware, and Nothing OS keyguard could not be exercised here.
- **home-screen "+" pickers (Req 1)** — removed a ring favorite from the long-press dialog and saw the **+** bubble appear on the ring (`contentDescription "Add app to favorites"`, label `Add app`). Tapping it opened *Add to your ring* over the home page with *5 installed apps you can add*; typing `cam` narrowed the list to Camera; adding moved the counter and kept the picker open. At 8 of 8 the sheet showed the full-limit note and **Manage favorite ring**. Removing a tray app showed the **+ Add app** tray tile; its picker showed *Add to your tray*, *4 of 5 in the bottom tray*, added Chrome to reach *5 of 5*, and then showed the full-limit note with **Manage bottom tray**. Scrim/Back/X close all returned to the home screen. During the tray remove dialog the *Open tray editor* shortcut was also visible.
- **Settings → Lock & Shade** — the section rendered with the explanation, Accessibility service, Paper lock screen, Paperleaf dropdown, Notification access, Sound mode access rows, preview buttons and privacy/limits note, with the About row reading **Paperleaf 1.6.0**. The status rows refreshed from Off to On after returning from system settings; switching the accessibility service on via `adb shell settings put secure enabled_accessibility_services ...` bound `Paperleaf Lock & Shade` (`dumpsys accessibility` showed `TYPE_WINDOW_STATE_CHANGED, TYPE_WINDOWS_CHANGED`, `notificationTimeout=80`).
- **lock screen preview** — **Preview lock screen** opened the full-screen themed lock screen (`LOCK SCREEN PREVIEW`, notification pill `Notifications · swipe down` when no listener / `N notifications · swipe down` with one, **Sound mode**, **Flashlight**, **Camera**, **Unlock/Close preview**). Sound mode cycled Sound on → Vibrate → Sound on; a blocked step to Silent showed the Do Not Disturb note, and after `cmd notification allow_dnd` Silent worked too. Flashlight showed *This phone doesn't have a flashlight.* on the emulator. Camera launched `com.android.camera2/...SecureCameraActivity`; Back returned to the lock preview and **Close preview** returned to Settings. Tapping the pill/swiping down slid the Paperleaf dropdown over the lock screen.
- **dropdown preview and interception** — **Preview dropdown** and the lock-screen dropdown both rendered the translucent paper sheet with **Sound mode**, **Flashlight**, **Wi-Fi**, and the *Notification access is off* state with **Open notification access** when no listener was bound; Wi-Fi opened `Settings$WifiSettingsActivity`. With the accessibility service bound and **Paperleaf dropdown** enabled, `cmd statusbar expand-notifications` on the home screen opened the stock shade, which the service folded away and replaced with the focused Paperleaf dropdown (`PaperleafShadeActivity`) in about 0.3 s; closing it returned focus to `MainActivity`. With the switch off, the stock shade stays as shipped.
- **notification cards** — after enabling access with `cmd notification allow_listener` and binding `PaperleafNotificationListener` (`dumpsys notification` live listener list), a helper app's notifications appeared as paper cards with monogram seal, app name (`NotifyTest`), relative time (`now`), title, and detail. Tapping a card opened its `PendingIntent` (`Settings`) and the dropdown closed; tapping **×** cancelled that notification in Android and removed its card; the bin cleared the remaining listed notifications (system notification list then had none) and the sheet returned to *All quiet*; a newly posted notification appeared live on the next pull-down.
- **stability and release check** — the signed `Paperleaf-v1.6.0.apk` installed over the debug/signed builds and launched on the home screen; no `FATAL EXCEPTION` for Paperleaf was seen in logcat during these checks. BlueStacks' own config was restored byte-for-byte afterwards (`bst.enable_adb_access="0"`, SHA-256 `837B5A945D5FCD8D8EEEF6BF132E2B790D3882459811299939ECD754BFE09454`).

### Runtime smoke test (1.5.0)
Installed the signed release APK on **BlueStacks Pie64 (Android 9 / API 28)** over adb at 900×1440 @ 240 dpi (600×960 dp):
- **aligned grid** — dragged placed page apps, ring favorites, and drawer apps onto the page: every landing was on the 4×6 grid (verified through the accessibility bounds) at the snapped slot nearest the release point, never at raw floating coordinates; an outlined **Aligned drop slot** highlight follows the ghost while dragging (captured mid-drag); ring favorites and tray apps leave their source and snap onto the grid; legacy 1.4.0 free-form placements were snapped onto free slots on upgrade and survived force-stop/relaunch.
- **page app hold/remove** — hold-still on a placed page app opened *Remove from your page?* with **Keep** / **Remove**; **Keep** left the app in place; holding and moving moved the app.
- **recent apps** — drawer filter row shows **All apps / Recent / Favorites · 8**; the empty Recent tab shows *0 recent apps · newest first*, the *No recent apps yet* card, and **Show all apps** (returns to All apps). After launching Clock and Camera, Recent showed *2 recent apps · newest first* with Camera before Clock, in recency order rather than A–Z.
- **recognizable icons** — the drawer rendered distinct icons for every visible app: BlueStacks (`BS` seal + badge), Camera (camera glyph + `CA` badge), Chrome (globe + `CH`), Clock (clock glyph + `CL`), Contacts (person + `CO`), Files (folder + `FI`), Gallery (image + `GA`), Home (`HO` seal), Play Games (gamepad + `PG`), Play Store (clean signature glyph, no badge), Sportzfy (`SP` seal).
- **drawer drag-to-place without an option sheet** — long-pressing and dragging Camera, Play Store, Sportzfy, Contacts, and Play Games from the drawer closed the drawer, showed the *placed on your page* / *moved on your page* toast, and landed each app on the snapped grid slot; dragging an already-placed app from the drawer moved it to the new snapped spot. Holding still on Camera and releasing opened the action sheet with **Open app**, **App info**, and **Remove from favorites** plus the hold-and-drag tip, with no place-on-home button.
- **stability** — no `FATAL EXCEPTION`, crash-buffer entry, or ANR for `com.paperleaf.launcher` during the checks.
- **Covered by unit tests, not re-run in the 1.5.0 emulator pass:** SAF backup/restore UI round-trip with the new `recentApps` field (BackupCodecTest round-trips it and legacy/free-form imports), and every widget/theme control from 1.4.0 (unchanged in 1.5.0).

### Runtime smoke test (1.4.0)
Installed and exercised the signed release APK on **BlueStacks Pie64 (Android 9 / API 28)** over adb with a 900×1440 override at 240 dpi (600×960 dp), then at 900×1200 (600×800 dp):
- **phone icon fix**: theme studio previews and app icon plates keep the PHONE and WhatsApp glyphs inside their slots.
- **free page apps**: placed apps survive force-stop/relaunch; dragging a page app, a ring favorite, or a tray app to a new spot moves it (ring or tray apps are removed from their source and added as page apps); hold-without-drag opens the remove confirmation for ring, tray, and page apps.
- **app drawer placement**: long-press an app shows **Place anywhere on home page** or **Already on home page** when it is already placed.

- **tray first run**: fresh install auto-seeded the five-slot tray (on this emulator image: Chrome, Camera, Clock, Gallery, Contacts) with no Edit tile at 5/5;
- **dock hold-to-remove**: long-pressed Chrome in the tray, saw the *Remove from your tray?* dialog with **Open tray editor** / **Keep** / **Remove**, tapped **Remove**; the tray dropped to 4 apps and an **Edit tray +** tile appeared;
- **tray editor**: opened from the **Edit tray** tile; moved Clock earlier (order became Clock, Camera, Gallery, Contacts, Chrome), added Chrome back (5 of 5, add + search list hidden by tray-full note), then removed all five apps one by one and saw the *Your tray is empty* card with **Reset to everyday basics**; went home and saw the single **Add tray apps** button;
- **tray persistence**: forced-stopped and relaunched; the empty tray stayed empty (and the Overland theme, tray order, and 4-card widget deck from earlier steps were preserved), proving `trayInitialized` survives a deliberately empty tray; tapped **Add tray apps** → **Reset to everyday basics**, and the basics order Chrome, Camera, Clock, Gallery, Contacts was restored;
- **ring hold-to-remove**: long-pressed Camera on the favorite ring, saw *Remove from your ring?* with **Rearrange ring instead** / **Keep** / **Remove**, tapped **Rearrange ring instead** and entered edit mode (minus buttons, *Tap two apps to swap. Tap minus to remove.*, **Manage**, **Done**), then tapped **Done**;
- **widget hold-to-remove**: long-pressed the Month calendar card, saw *Remove Month calendar?* with **All widget settings** / **Keep** / **Remove**, tapped **Remove**, and the deck switched to *Widget 1 of 3* with Battery first; re-added Month calendar from the Widgets manager (deck back to 4, calendar at position 4);
- **new themes**: applied **Steel Works**, **Blueprint**, **Carbon**, and **Overland** from Theme Studio and screenshot-checked each home screen: distinct palettes/wallpapers, workshop clock with ruler ticks, drafting-grid clock with corner brackets, segmented clock with signal-green bar, field-watch analog dial with minute track/compass arrow; new mascots (hard hat, goggles, visor, ranger hat), new icon ornaments (rivets, drafting grid, circuit traces, compass rose), and new wallpaper motifs (cog/nut/ruler, drafting compass/grid, hex weave/chevrons, contour rings/peak/compass);
- **new calendar styles**: re-added Month calendar and viewed it on Overland (trail-orange diamond around today, editorial header) and Steel Works (stamped mono `DECEMBER / 2026` header with accent bar, orange squared today badge);
- **compact layout**: switched to 900×1200 (600×800 dp) on Overland with the 4-card deck; compact analog clock, ring, card, page dots, tray and swipe hint all fit without clipping;
- **in-place update**: installed the rebuilt release APK over the previous 1.3.0 build with `adb install -r`; Overland, tray order, and the widget deck were preserved;
- **stability**: no `FATAL EXCEPTION`, crash-buffer entry, or ANR for `com.paperleaf.launcher` in logcat during the checks.
- **Also re-run in 1.4.0:** ring spinning (a tangential drag rotated the favorite ring and reordered slots), swipe-up drawer opening, and drag/place/remove flows for ring, tray, and page apps.
- **Not re-run in 1.4.0:** SAF backup/restore UI round-trip (tray and home-app fields are covered by the `BackupCodecTest` and `HomePlacementTest` tests), every widget editor control beyond re-adding the calendar, and the full set of theme preview/wallpaper screenshots (Blueprint/Carbon calendar styles and all 16 wallpapers per new theme are code/unit-test verified, not each captured).

### On-device checks for 1.12.1

- Move the stack to each position. Check the calendar and water controls, drag a card through the list in Widgets, then reopen Home. Check that the new position and order survive restarting the launcher.

- Enable swipe and wake. In another app pull from the top center tab, dismiss the dropdown and confirm the same app remains open. Use both corners for Android’s shade. Disable Top swipe across apps to verify the tab disappears. Test after a rotation and an unlock.
- With the service connected and Themed lock screen enabled, lock and wake the phone. Check Shortcuts, private notification handling, Android authentication, and dismissal after fingerprint unlock. Check the wake status in Lock & Shade. Disable the lock option and verify only Android’s normal lock screen appears.
- Choose a photo or live wallpaper, change the launcher theme and reopen home. Select a paper thumbnail, change only the lock wallpaper, then change the home wallpaper in Android. Only the last change should switch the launcher back to My phone. Link a lock image, change the theme, then manually replace the lock photo. Verify that the next theme change preserves the new picture.
- Check the drawer, ring, tray, widgets and keyboard on the target screen size.

---

## Design notes

- **One source of visual truth:** all colors, type roles, icon skins, texture, clock/calendar styles, and mascots come from `theme/ThemeCatalog.kt` and `Palette.kt`. `PaperTheme` maps the palette to Material 3 `ColorScheme` plus Paperleaf's semantic tokens.
- **Static Canvas drawing:** icons, wallpapers, mascot, analog clock, and calendar are composed from paths and primitives; there is no bitmap loading and no continuous animation loop. The only live updates are the clock minute and the ring's rotation state while spinning.
- **Shared wallpaper renderer:** `drawPaperleafWallpaper` is a `DrawScope` extension used by the home canvas, live thumbnails, theme previews, and the off-screen `Bitmap` sent to `WallpaperManager`, so lock-screen art matches the in-app picker exactly.
- **Ring gesture arbitration:** the ring's pointer handler only claims touches that start in the icon band and move more tangentially than radially; radial drags are never consumed so the existing swipe-up/down drawer and search gestures keep working. Rotation is accumulated as wrapped angle deltas, so it follows the finger in both directions. Fling velocity feeds `exponentialDecay`, then a `spring` snaps to the nearest `360°/count` slot.
- **Tray resolution:** `DockApps.resolve` returns `DockApps.choose` (basics) until `trayInitialized` is true; afterwards it returns the saved package order, skipping uninstalled apps, de-duplicating, and capping at five. That keeps upgrades and legacy-backup restores feeling automatic while giving full control once the user edits, empties, or resets the tray.
- Widget gestures use the initial pointer pass. Vertical movement past touch slop starts a drag. Taps and horizontal swipes stay with the controls and pager. The saved `widgetPosition` is independent of `widgetOrder` and defaults to Bottom in older backups.
- **Hold-drag gestures:** ring favorites, tray apps, and page apps share a long-press-to-lift detector; after the long-press delay the item is lifted and subsequent moves are consumed, so ring rotation and the drawer/search swipes still win before the delay, and a drag can move the app anywhere on the home page.
- **Back handling:** the root `BackHandler` is declared before screen content so inner handlers (drawer action sheet → drawer, screens → home) win while they are active.
- **Data safety:** DataStore holds preferences; backup files are generated as plain JSON only on explicit user action. `allowBackup="false"` plus exclusion rules keep preferences out of Android cloud/device-transfer backups.
- **No third-party runtime libraries** beyond AndroidX/Compose, DataStore, and Kotlin stdlib; JVM tests use JUnit 4 and `org.json`.

# Android_launcher_Paperleaf
