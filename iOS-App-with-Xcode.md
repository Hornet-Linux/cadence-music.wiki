# Running the iOS App with Xcode

This guide builds the iOS app (`apps/ios`) from source on a Mac and installs it on your iPhone or iPad straight from Xcode, using a free Apple ID. If you just want to install the prebuilt app without a Mac, use **Cadence.ipa** from the [latest release](https://github.com/Hornet-Linux/cadence-music/releases/latest) with Sideloadly or AltStore instead (see [docs/IOS.md](https://github.com/Hornet-Linux/cadence-music/blob/main/docs/IOS.md)).

The app is a small native shell around your server's web player at `/app`, so you need a running Cadence server to use it (see [[Getting Started]]).

## What you need

- A Mac with **Xcode 16** or later (free from the Mac App Store)
- **[XcodeGen](https://github.com/yonaskolb/XcodeGen)**: `brew install xcodegen`
- An **Apple ID** (a free one works; no paid developer account needed)
- An iPhone or iPad on **iOS 16** or later, and a USB cable (or the same Wi-Fi network once paired)

## 1. Generate the Xcode project

No `.xcodeproj` is checked in; it's generated from `apps/ios/project.yml`.

```bash
git clone https://github.com/Hornet-Linux/cadence-music.git
cd cadence-music/apps/ios
xcodegen generate
open Cadence.xcodeproj
```

Run `xcodegen generate` again whenever you pull changes that add or move files under `apps/ios`. Regenerating overwrites the signing changes below, so you'll need to redo step 3 afterwards.

## 2. Add your Apple ID to Xcode

**Xcode → Settings → Accounts**, click **+**, choose **Apple ID** and sign in. Xcode creates a free "Personal Team" for you.

## 3. Set up signing

The project is configured to build *unsigned* (CI produces an IPA that Sideloadly/AltStore re-sign), so turn signing back on locally:

1. In the Project navigator, select the **Cadence** project, then the **Cadence** target.
2. **Build Settings** tab → search for `Code Signing Allowed` → set it to **Yes**.
3. **Signing & Capabilities** tab:
   - Tick **Automatically manage signing**.
   - **Team**: pick your *Your Name (Personal Team)*.
   - **Bundle Identifier**: change `net.hornetlinux.cadencemusic` to something unique to you, e.g. `com.yourname.cadence`. Free accounts can't reuse an ID someone else already registered.

Xcode should now show a provisioning profile with no red errors.

## 4. Prepare your iPhone

1. Connect the iPhone to the Mac with a cable and unlock it. Tap **Trust** on the phone if asked.
2. Turn on **Developer Mode**: **Settings → Privacy & Security → Developer Mode** → on. The phone restarts; confirm **Turn On** after it boots. (The option only appears after the phone has been connected to Xcode once — if it's missing, do step 5 first and come back.)
3. Optional: in Xcode, **Window → Devices and Simulators**, select your phone and tick **Connect via network** to run it over Wi-Fi later.

## 5. Build and run

1. In the toolbar's run destination menu (next to the Cadence scheme), choose your iPhone.
2. Press **⌘R** (Product → Run).
3. The first time, iOS blocks the app from an "Untrusted Developer". On the phone: **Settings → General → VPN & Device Management**, tap your Apple ID under *Developer App* and tap **Trust**. Then press ⌘R again.

To try it without a phone, choose any iPhone **Simulator** as the destination instead — no signing setup needed.

## 6. First launch

Enter your server's address (e.g. `music.example.com`) and sign in. To switch servers later: **Settings → Server → Change server** in the app.

The app shows your server's web player, so updating the server gets you the latest player; you only need to rebuild for changes to the native shell.

## Free Apple ID limits

- The app **stops opening after 7 days**. Reconnect the phone and press ⌘R again to re-sign it; your sign-in is kept.
- At most **3** sideloaded apps per device and **10** app IDs per week.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| *"Signing for Cadence requires a development team"* | Pick your Personal Team in Signing & Capabilities (step 3). |
| *"Failed to register bundle identifier"* / *"not available"* | Change the Bundle Identifier to something more unique. |
| Code signing settings are greyed out or ignored | `Code Signing Allowed` is still **No** in Build Settings. |
| Signing changes disappeared | You ran `xcodegen generate` again; redo step 3. |
| Phone shows as *unavailable* or *not paired* | Unlock it, re-plug the cable, tap Trust, and make sure Developer Mode is on. |
| *"Untrusted Developer"* on launch | Trust your Apple ID in VPN & Device Management (step 5). |
| App suddenly won't open after a week | The free signature expired; run it from Xcode again. |
| Spotify won't play | Expected: Spotify's Web Playback SDK isn't supported in iOS web views. See [[Known Issues]]. |

More: [[Development]] · [[Troubleshooting]]
