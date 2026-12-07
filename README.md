<p align="center">
  <img src="images/icon.png" width="96" alt="ALR Bridge icon">
</p>

<h1 align="center">ALR Bridge</h1>

<p align="center">
  <b>See your Android phone's notifications on your Windows PC, and answer them there.</b><br>
  Free. No account, no cloud: your phone and your PC talk directly over your own Wi-Fi.
</p>

<p align="center">
  <a href="https://github.com/r1zaac/alr-bridge-releases/releases/latest"><b>⬇ Download the latest version</b></a>
</p>

![ALR Bridge on the PC: the paired phone on the left, its notifications grouped by app on the right](images/pc-home.png)

## What it does

<img src="images/pc-popups.png" width="320" align="right" alt="Chat pop-ups in the corner of the desktop">

- **Your phone's notifications on the PC**, only from the apps you choose (WhatsApp, Gmail, Messages…), grouped by
  app, with their real icons.
- **Pop-ups in the corner of the desktop**, one per chat, with the messages and the sender's photo. They stay on top
  but never take over your keyboard.
- **Reply from the PC** and use the app's own buttons (*Mark as read*, *Archive*…). The phone does it, just as if
  you had tapped it there.
- **Click a pop-up** to open that chat or email on the phone.
- **Dismiss on one, gone on both:** dismiss a notification on the PC and it goes from the phone, and the other way
  round.
- **Mute** a noisy app straight from its pop-up.
- **Copy and paste between phone and PC:** text you copy on the PC is ready to paste on the phone, and the other way
  round.
- **Updates itself**, on the phone and on the PC.
- Light and dark mode, following your phone and Windows.

<br clear="right">

## What you need

- An **Android phone** with Android 8.0 or newer.
- A **Windows PC** with Windows 11, 64-bit. Windows 10 should work too, but hasn't been tested.
- Both on the **same Wi-Fi**. A PC connected by cable to the same router is fine.

iPhones and Macs aren't supported.

## Install (once, about 5 minutes)

### 1. On the PC

1. Download **ALR-Bridge-PC-&lt;version&gt;.zip** from the
   [latest release](https://github.com/r1zaac/alr-bridge-releases/releases/latest).
2. Unzip it into a folder of your own, for example **Documents**. Not into *Program Files*: from there it can't
   update itself.
3. Open the **ALR Bridge** folder and start **ALR Bridge.exe**.
   - *Windows protected your PC?* Click **More info**, then **Run anyway**. Windows asks because the app isn't
     code-signed.
   - When Windows Firewall asks, allow **Private networks**.
4. ALR Bridge shows a QR code. Leave it on the screen.

> **Your Wi-Fi must be a *Private* network in Windows**, or the phone can't reach the PC: Settings → Network &
> internet → your Wi-Fi → **Private network**.

### 2. On the phone

1. On the phone, open the [latest release](https://github.com/r1zaac/alr-bridge-releases/releases/latest) and tap
   **ALR-Bridge-&lt;version&gt;.apk** to download it.
2. Open the downloaded file and tap **Install**. The first time, Android asks you to allow installs from your browser
   or file manager: allow it. Android asks because the app isn't from the Play Store.
3. Open **ALR Bridge**, tap **Scan QR code** and point the camera at the code on the PC.
4. Check that the **PC key** on the phone matches the one under the QR code on the PC, then tap **Pair**.

### 3. Choose what goes to the PC

1. On the phone's Home screen, tap **Allow notification access**, then **Open settings**, and switch on
   **ALR Bridge**.
   - *Restricted setting?* Android blocks this for apps installed from a file until you allow it: Settings →
     Apps → ALR Bridge → **⋮** (top right) → **Allow restricted settings**. Then try again.
2. Switch on **Mirroring**.
3. Tap **Apps**, switch on the apps you want on the PC, and tap **Done**.

That's it. Nothing is sent before these three steps. From now on, the phone connects by itself whenever the phone
and the PC are on the same Wi-Fi.

### Extras (optional)

- **Open chats from the PC:** on the phone, ⚙ **Settings → Open from the PC → Allow**, then switch on ALR Bridge
  (*Appear on top*). Clicking a pop-up on the PC then opens that chat on the phone.
- **Start with Windows:** on the PC, ⚙ **Settings → Start with Windows**. ALR Bridge then starts hidden in the tray,
  next to the clock.
- **Send copied text to the PC:** after copying on the phone, tap **Send copied text to PC** on the Home screen. To
  have copies go to the PC by themselves, tap **Turn on** under *Send copies to your PC by themselves* and follow
  the steps. This uses Android's Accessibility settings, so Android shows a warning first.
- **Hide message contents:** on the phone, in ⚙ Settings. The PC then shows only which app has a notification, not
  what it says.

## Updates

Both apps look for new versions by themselves. When one is out:

- **Phone:** tap **Update** on the Home screen. The first time, Android asks you to allow installs from ALR Bridge:
  switch on **Allow from this source**, go back and tap **Update** again.
- **PC:** click **Update** at the top of the window, then **Update and restart**.

Your pairing and settings stay. Every update is signed, and each file is checked before it is installed. To see what
changed, tap or click **What's new** next to the version number.

## Privacy

- **No account and no server.** Notifications go straight from your phone to your PC over your own Wi-Fi, encrypted.
  They don't pass through the internet or anyone else's computer, the developer's included.
- **Only what you choose.** Nothing is sent until you switch on mirroring and pick the apps. **Pause mirroring** on
  the phone stops everything at once.
- **Nothing is saved.** The PC keeps notifications in memory only. They are gone when you click **Clear all** or close
  ALR Bridge. The phone doesn't save them either.
- **Only your own phone can connect.** Pairing needs the QR code on your PC's screen, and each code works once, for 2
  minutes. **Disconnect and forget** on the PC removes a phone at once.
- **One internet connection:** to GitHub, to check for and download updates.
- No ads and no tracking.

## Something not working?

<details>
<summary><b>The phone can't reach the PC</b></summary>

- Are both on the same Wi-Fi? Guest networks often keep devices apart.
- Is ALR Bridge running on the PC? Look for its icon in the tray, next to the clock.
- Is your Wi-Fi a **Private** network in Windows? (See *On the PC* above.)
- Did you click *Cancel* when Windows Firewall asked? Open Windows Security → Firewall & network protection →
  **Allow an app through firewall** → **Change settings**, and tick **Private** next to ALR Bridge.
- Using the phone's hotspot instead of Wi-Fi? On the phone, enter the PC's address under ⚙ Settings → **PC address**.
  The PC shows them under ⚙ Settings → Advanced → *Addresses for your phone*.

</details>

<details>
<summary><b>Notifications stop while the phone is locked (Samsung and others)</b></summary>

- Settings → Apps → ALR Bridge → Battery → **Unrestricted**.
- Settings → Battery → Background usage limits: make sure ALR Bridge isn't under **Deep sleeping apps**.
- While mirroring works, the phone shows an ongoing notification, *Mirroring notifications to …*. If it is gone, open
  ALR Bridge once and mirroring starts again.

</details>

<details>
<summary><b>One-time codes show as "Sensitive notification content hidden"</b></summary>

Android 15 and newer hide one-time codes and similar content from apps like ALR Bridge, on purpose. ALR Bridge shows
what Android gives it and doesn't try to get around this.

</details>

<details>
<summary><b>Clicking a pop-up doesn't open anything on the phone</b></summary>

Switch on **Open from the PC** on the phone (see *Extras* above). A locked phone opens the chat after you unlock it.

</details>

<details>
<summary><b>A new phone, or another PC</b></summary>

- **Another phone on the same PC:** on the PC, click **Pair another phone** and scan the new code.
- **The phone with another PC:** install ALR Bridge on that PC too, then on the phone tap ⚙ Settings → **Pair again**.
  A phone is paired with one PC at a time.

</details>

**Still stuck, or found a bug?** [Open an issue](https://github.com/r1zaac/alr-bridge-releases/issues/new) (you
need a free GitHub account). Say what happened, your phone model and Android version, your Windows version, and the
ALR Bridge version (shown next to *What's new*).

> **Issues are public: anyone can read them.** Don't include personal messages, names, phone numbers, or screenshots
> that show them.

## Uninstall

- **Phone:** uninstall ALR Bridge like any other app.
- **PC:** in ⚙ Settings, switch off **Start with Windows**. Right-click the tray icon, **Exit**, and delete the
  **ALR Bridge** folder. To remove its pairings and settings too, also delete the folder `%LOCALAPPDATA%\ALRBridge2`.

## Files in each release

| File | For |
|---|---|
| `ALR-Bridge-<version>.apk` | the Android phone |
| `ALR-Bridge-PC-<version>.zip` | the Windows PC |
| `update.json` | the apps themselves: it tells them a new version is out |

---

ALR Bridge is a free personal project, provided as is, without any warranty. Its source code isn't public; this
repository holds only the release files and their notes.
