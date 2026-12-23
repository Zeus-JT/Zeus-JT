<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=180&section=header&text=Jeremy%20Tineo&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Zeus-JT%20%7C%20Dominican%20Republic%20%F0%9F%87%A9%F0%9F%87%B4&descAlignY=58&descSize=16" width="100%" />

<a href="https://github.com/Zeus-JT">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2800&pause=900&color=2EC4B6&center=true&vCenter=true&width=520&lines=I+build+my+own+tools;SideStore+%26+iOS+sideloading+enthusiast;Self-hosting+%3E+depending+on+public+servers;Learning+by+doing%2C+every+day" alt="Typing SVG" />
</a>

<br/>

**🇬🇧 English** · [🇪🇸 Versión en español](#-versión-en-español)

<img src="https://komarev.com/ghpvc/?username=Zeus-JT&label=Profile%20views&color=2ec4b6&style=flat" alt="Profile views" />
<a href="https://instagram.com/soy_jerem7"><img src="https://img.shields.io/badge/Instagram-%40soy__jerem7-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram" /></a>

</div>

---


## 🧭 What's in this profile
- [📱 Start here: SideStore + LiveContainer guide](#-sidestore--livecontainer-what-they-are-and-how-to-install-them) — install this first, everything starts here
- [🚀 Featured projects](#-featured-projects) — my Anisette server, server list and app source
- [🗂️ WQ Files](#️-wq-files-browse-your-apps-data) — browse your apps' data
- [🖥️ Henge](#️-henge-macos-on-your-iphone) — macOS on your iPhone
- [⚡ StikDebug](#-stikdebug-enable-jit-from-your-iphone) — enable JIT from your iPhone
- [📦 iPadn](#-ipadn-get-back-removed-app-store-apps) — get back removed App Store apps
- [🤖 Andarium](#-andarium-full-android-on-your-iphone) — full Android on your iPhone
- [🛠️ GestaltEdit & GestaltX](#️-gestaltedit--gestaltx-unlock-hidden-iphone-features) — unlock hidden iPhone features
- [✨ Facet](#-facet-deep-ios-customization-without-a-jailbreak) — deep iOS customization: camera switches, Liquid Glass, permanent AirDrop
- [🧰 More tools](#-more-tools-in-my-source) — LiveContainer, Feather, UTM, Yattee, VLC, iSH, SideStore, AltStore, SparseBox and Erosion
- [🐦 Flappy Bird](#-flappy-bird)
- [🎮 Game emulators](#-game-emulators-in-my-source) — Delta, DolphiniOS, PPSSPP, Provenance, MeloNX and RetroArch
- [🇪🇸 Versión en español](#-versión-en-español)

## 👋 About me

Hi! I'm **Jeremy**, a student and tech enthusiast from the **Dominican Republic** 🇩🇴.

I like figuring out how things work under the hood — especially iOS, sideloading and self-hosted services. When the public servers kept failing me, I stopped depending on them and built my own. That's kind of my philosophy: **if it doesn't work, build it yourself.**

- 🔧 Currently tinkering with **SideStore / LiveContainer** and Anisette servers
- ☁️ Self-hosting on **Render** + **GitHub**
- 🎬 Making explanatory **YouTube Shorts** in Spanish
- 🌱 Learning a little bit of everything, one project at a time
- 💬 Ask me about sideloading, iOS tweaks or self-hosting for free

---

## 🛠️ Tech & tools

<div align="center">

<img src="https://skillicons.dev/icons?i=github,git,docker,linux,apple,vscode,html,css,js,python&perline=10" alt="Tech stack" />

<br/><br/>

![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-000000?style=for-the-badge&logo=apple&logoColor=white)

</div>

---

## 🚀 Featured projects

### 🛰️ [anisette-server-rs](https://github.com/Zeus-JT/anisette-server-rs) — my own Anisette server

**Where it came from:** SideStore kept giving me the **503 error** and the public Anisette servers were down or painfully slow. I was tired of depending on public servers because they always fail — so I made my own.

**How I built it:**
- 🍴 Forked **[fdkevin0/anisette-server-rs](https://github.com/fdkevin0/anisette-server-rs)**, a Rust Anisette V1/V3 server with Android, macOS and Windows ADI backends
- ☁️ Deployed it **for free on Render** as a Docker web service (macOS backend, V3-only stateless mode), so it runs 24/7 with my own address
- 📋 Hosted my personal server list right here on GitHub ([jt-server-list](https://github.com/Zeus-JT/jt-server-list)) and pointed SideStore to it

**The hard part:** my SideStore is a **LiveContainer + SideStore nightly**, and sign-in kept failing with `InvalidIdentifier`. The server only accepted identifiers in one strict Base64 format, and my nightly sends them differently — the public servers accept them, this one didn't.

**My fix:** I patched `crates/anisette/src/protocol.rs` in my fork so the server accepts identifiers the same way the public servers do (unpadded / URL-safe Base64 and UUID formats), redeployed from my own GitHub, and SideStore finally signed in. ✅

**Next challenge:** Render's free tier sleeps after ~15 minutes idle, so I'm setting up an iOS Shortcut that wakes the server automatically before SideStore refreshes my apps.

#### 📖 Want your own? Here's the guide

You only need a free **GitHub** account and a free **Render** account:

1. **Fork** [fdkevin0/anisette-server-rs](https://github.com/fdkevin0/anisette-server-rs) on GitHub. If your SideStore is a nightly and you hit `InvalidIdentifier`, patch `crates/anisette/src/protocol.rs` in your fork like I did, so it accepts identifiers the same way the public servers do.
2. On **Render**, create a **Web Service** connected to your fork: runtime **Docker**, plan **Free**.
3. Set these environment variables:
   - `ANISETTE_BACKEND=macos`
   - `ANISETTE_LISTEN=0.0.0.0:10000`
   - `ANISETTE_V3_ONLY=true`
   - Health check path: `/v3/client_info`
4. When Render gives you your address (`your-server.onrender.com`), create a small repo on your GitHub with a `servers.json` file pointing to it:
   ```json
   [
     {
       "name": "My Server",
       "address": "https://your-server.onrender.com",
       "kind": 2
     }
   ]
   ```
5. In **SideStore**: paste the raw link of that `servers.json` in **Anisette Servers > Server List URL**, refresh the list and select your server.
6. Turn **OFF** On-Device Anisette (Settings > User Customizations) and **OFF** Auto Rotation.
7. In **Client Config > Remote Server Sync**: tap **Fetch**, then **Save as Overrides**.
8. Tap **Reset adi.pb** (don't keep headers), force-close SideStore, reopen it and sign in. 🎉

#### ⏰ Bonus: wake it up automatically with a Shortcut

Render's free tier sleeps after ~15 minutes idle and takes about a minute to wake up — SideStore won't wait that long, so refreshes can fail. Fix it with an iOS Shortcut:

1. Open **Shortcuts** and create a new one, e.g. **Refresh SideStore**.
2. Add **Get Contents of URL** with `https://your-server.onrender.com/v3/client_info` — this wakes the server.
3. Add **Wait**: **60 seconds**.
4. Add SideStore's **Refresh All Apps** action.
5. Optional but recommended: in **Automation**, run it daily at a time when your iPhone is on Wi-Fi with LocalDevVPN on, set to **Run Immediately**.

Now your server wakes up first, and SideStore refreshes without failing. No more depending on public servers. 💪

> 📲 **My shortcut:** I built [Refresh SideStore](https://www.icloud.com/shortcuts/dfcc085b5ee5484593afb1f83e88ed79) and run it with a daily automation at **7:00 PM** — it wakes my server and refreshes my apps on its own.

### 📋 [jt-server-list](https://github.com/Zeus-JT/jt-server-list)
My personal SideStore server list (`servers.json`), hosted right here on GitHub.

### 📦 [jt-source](https://github.com/Zeus-JT/jt-source)

My own app source for SideStore, LiveContainer and AltStore. **How to add it:** in SideStore/AltStore go to **Sources > + > Add manually** and paste this link (same in LiveContainer, under Sources):

`https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`

### 🎵 Apps I use

- **[EeveeSpotify](https://github.com/SideloadLabs/EeveeSpotifyReincarnated)** — the Spotify tweak I run on my iPhone (currently on v7.5.0)

## 📱 SideStore + LiveContainer: what they are and how to install them

This is the setup I use every day, explained in detail.

### What is SideStore?
[SideStore](https://github.com/SideStore/SideStore) is an open-source app store for iPhone and iPad that lets you install `.ipa` files (iOS app files) with your own Apple ID, no jailbreak. It is a fork of AltStore, but with a big difference: after the first setup with a computer, it works **entirely on the iPhone** — it installs and refreshes apps by itself using a local VPN (LocalDevVPN) and an Anisette server. With a free Apple ID you can have up to **3 sideloaded apps** at once, and they must be refreshed every **7 days** (SideStore does it automatically if you let it).

### What is LiveContainer?
[LiveContainer](https://github.com/khanhduytran0/LiveContainer) is an app that **runs other apps inside itself**, without really installing them. That breaks the 3-app limit: you can keep dozens of `.ipa` apps inside LiveContainer and they all count as **one** app slot. The combined build, **LiveContainer + SideStore**, puts SideStore inside LiveContainer, so the whole setup uses a single slot and leaves the other two free. That's exactly what I run: a LiveContainer + SideStore nightly.

### Where they come from (official repos and IPA files)
- **SideStore:** [github.com/SideStore/SideStore](https://github.com/SideStore/SideStore) — IPA in its [Releases](https://github.com/SideStore/SideStore/releases)
- **LiveContainer:** [github.com/khanhduytran0/LiveContainer](https://github.com/khanhduytran0/LiveContainer) — `LiveContainer+SideStore.ipa` in its [Releases](https://github.com/khanhduytran0/LiveContainer/releases)
- **iloader:** [github.com/nab138/iloader](https://github.com/nab138/iloader) / [iloader.app](https://iloader.app) — the computer program that installs everything
- **LocalDevVPN / WireGuard:** the local VPN SideStore needs to install and refresh apps on-device. LocalDevVPN is no longer on the App Store, so use the free **WireGuard** app instead with the LocalDevVPN configuration profile from SideStore's docs
- **Docs:** [docs.sidestore.io](https://docs.sidestore.io)

Only download from these official places. Random "SideStore IPA" sites are how people get malware or lose their Apple ID.

### Method 1: install with a computer using iloader (recommended first setup)
You need: a Windows, Mac or Linux computer, a USB cable and your Apple ID (a free one works).

1. On the computer, install **iloader** from its official repo above. On Windows, also install **iTunes** (iloader needs its drivers).
2. On the iPhone, install **WireGuard** from the App Store (LocalDevVPN is no longer available there) and import the LocalDevVPN configuration profile from SideStore's docs, then turn the VPN on.
3. Plug the iPhone into the computer with the cable and tap **Trust** on the iPhone.
4. Open **iloader**, tap **Add Account +** and sign in with your Apple ID.
5. Select your iPhone under **Devices**.
6. Under **Installers**, choose **LiveContainer + SideStore (Stable)** — or plain **SideStore (Stable)** if you don't want LiveContainer. iloader signs it, installs it and places the pairing file automatically.
7. On the iPhone, go to **Settings > General > VPN & Device Management** and trust the developer certificate.
8. Open **LiveContainer** (or SideStore), sign in with the same Apple ID, and let it refresh. Done: from now on you install and update apps from the iPhone itself, no computer needed.

### Method 2: install apps from the iPhone itself (once SideStore is set up)
- **From a source:** in SideStore go to **Sources > + > Add manually**, paste the source link (for example [mine](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json)) and install apps from there, with updates.
- **From an IPA file:** download the `.ipa` on the iPhone (from the developer's official GitHub Releases), then in SideStore go to **My Apps > +** and select the file. In LiveContainer, tap **+** and select the `.ipa` to run it inside the container.
- **Refresh:** keep the WireGuard (LocalDevVPN) VPN on and let SideStore refresh your apps before the 7 days run out. I automated mine with a Shortcut that runs every day at 7:00 PM.

### My own twist
Public Anisette servers kept failing me with the 503 error, so I built my own server, my own server list and my own app source — they're all in the projects above. If it doesn't work, build it yourself. 💪

## 🗂️ WQ Files: browse your apps' data

[WQ Files](https://github.com/kolbicz/WQFiles), by kolbicz, is an open-source file browser that lets you explore the **internal data of your apps** — files, caches and documents that iOS normally hides — with no jailbreak. Great for cleaning caches that eat your storage, backing up app data, or just seeing what's inside. It's in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating itself whenever a new official version comes out.

### How to install it
1. Add my source in SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Search **WQ Files** and install it.
3. When signing, enable **App Groups** if SideStore asks — it needs them to reach other apps' data.

### Important
- You can view, copy, edit and delete other apps' files. Deleting or changing the wrong thing can break an app or lose its data — back up first and don't touch what you don't recognize.

## 🖥️ Henge: macOS on your iPhone

[Henge](https://github.com/Leviidev/Henge), by Leviidev, runs **macOS on iPhone and iPad** with its own emulator. It downloads Apple's official restore image and installs macOS right on the device — no Mac needed. Safari and Discord run, the clipboard and a shared folder work between macOS and the device, and the screen acts as a Magic Trackpad 2 with macOS gestures. It's also in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), and it updates itself there whenever a new official version comes out.

### What is it for?
Experimenting, learning macOS, running Mac apps on the go, and honestly, showing off. It's emulation, so it runs slower than a real Mac, especially at login. It's not for heavy work.

### Requirements
- iOS 17 or later, A14 or M1 chip or newer
- **JIT enabled** (see below)
- About **43 GB free** for a full install — less with macOS Sonoma (14.1 GB download) or Ventura (12.3 GB)

### How to install it
1. Add my source in SideStore (**Sources > + > Add manually**): `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json` — or Henge's official source: `https://raw.githubusercontent.com/Leviidev/Henge/main/repo.json`
2. Install **Henge** from the source.
3. Enable JIT (next section) **before** starting your first Mac.
4. Open Henge, go to the **Install** tab, pick a macOS version (Sonoma or Ventura if you're short on storage) and let it download and install.
5. Start your Mac, log in, and use the screen as a trackpad.

### How to enable JIT
JIT (just-in-time compilation) is what makes the emulator fast enough to be usable. Without it, Henge won't run a Mac properly. Options:
- **StikJIT (built into Henge, iOS 26 or later):** open Henge and tap **Turn On JIT** in the Install tab. It uses the local VPN (WireGuard with the LocalDevVPN profile) to attach to itself, no computer needed.
- **StikDebug:** install StikDebug, pair it with your iPhone once using a computer, then use it to enable JIT for Henge before opening your Mac.
- **TrollStore or jailbreak:** if you have either, JIT works directly, no extra steps.

Tip: enable JIT every time before starting a Mac session, and keep the VPN on while it attaches.

## ⚡ StikDebug: enable JIT from your iPhone

[StikDebug](https://github.com/StikDebug/StikDebug) is an open-source on-device debugger and **JIT enabler** for iOS 17.4 and later. JIT (just-in-time compilation) is what makes emulators and heavy apps run fast; iOS normally blocks it, but StikDebug turns it on **from the iPhone itself**, no computer needed every time. It's the missing piece apps like Henge and game emulators need to run properly. It's also in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating itself whenever a new official version comes out. Official source: `https://stikdebug.xyz/index.json` (it's no longer on the App Store).

### How to install and set it up
1. Install **StikDebug** from my source (or its official source above) in SideStore.
2. **Pairing file (one time):** connect your iPhone to a computer, open **iloader**, go to **Manage Pairing File** and tap **Place** next to StikDebug. This file is what lets StikDebug talk to iOS like a trusted computer.
3. **Loopback VPN:** in StikDebug go to **Settings > Set Up Loopback VPN** and import the profile (sing-box MT). LocalDevVPN is no longer on the App Store; WireGuard with the profile also works.
4. **Enable JIT:** open StikDebug, tap **Enable JIT** and pick the app. It launches with JIT on.
5. **In LiveContainer:** set StikDebug as the JIT enabler in LiveContainer's settings and turn on **Launch with JIT** for each app that needs it.

Note: the app you accelerate must support JIT (`get-task-allow` entitlement). On iOS 26 some apps also need a JIT script; StikDebug ships scripts for known apps and assigns them automatically.

## 📦 iPadn: get back removed App Store apps

[iPadn](https://github.com/mengangs/ipadn), by mengangs, searches, downloads and installs **the apps you already own**. Its superpower: apps that were **removed from the App Store** — if you downloaded an app before with your Apple ID, iPadn finds it by App ID or name and downloads it again, even though it's no longer for sale. It also downloads **older versions** of your apps, compares prices across countries, and handles TestFlight betas. Free, open source (GPL-2.0), no ads. It's in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating itself whenever a new official version comes out. Official source: `https://raw.githubusercontent.com/mengangs/ipadn/main/altstore-source.json`

### How to use it
1. Install **iPadn** from my source (or its official source above) in SideStore.
2. Sign in with the Apple ID you originally downloaded your apps with.
3. Search the app by name or App ID, pick the version you want and download it.
4. Install it right from iPadn.

### Important
- It only works with apps **you already acquired** with your account. It doesn't give away paid apps or bypass Apple's ownership checks, and if Apple withdrew the download completely, there's no way to get it back.
- Since it asks for your Apple ID, only download it from official channels (its GitHub or my source). There are fake sites impersonating iPadn to steal accounts.
- The public repo is archived at v2.3.5; newer versions come out first on its official Telegram, @ipadn_official.

## 🤖 Andarium: full Android on your iPhone

[Andarium](https://github.com/imxieyi/Kernarium), by imxieyi, runs **Android 17 (LineageOS 24) inside iOS** — a real Linux kernel running natively, with graphics through Metal. Not a web page, not a fake: real Android, with real Android apps, on your iPhone or iPad. It was on the App Store, but Apple removed it for replicating an Android operating system, so now it's sideload-only. Free and open source (GPL-2.0). It's in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating itself whenever a new official version comes out. Official source: `https://raw.githubusercontent.com/imxieyi/Kernarium/main/sideload/source.json`

### Requirements
- **iOS 26 or later**, iPhone or iPad with an A14/M1 chip or newer.
- The .ipa is about **1.3 GB**: keep free space and a good connection for the download.

### How to install it
1. Add my source in SideStore (or its official source above).
2. Search **Andarium** and install it.
3. Open it and let it set Android up the first time.

### Performance and JIT
- It works without JIT, but with JIT it's **more than twice as fast**. To enable it: assign the universal script to Andarium in StikDebug once, open Andarium from StikDebug, and tap **Turn on JIT** under Performance.
- Careful: 32-bit Android apps run much slower with JIT — if you use them, leave it off.
- With a free Apple ID, Android gets less RAM (SideStore doesn't keep the increased memory limit by default; AltStore 2.2+ does).

## 🛠️ GestaltEdit & GestaltX: unlock hidden iPhone features

**MobileGestalt** is the file where iOS stores which features your device supports. These two open-source editors change it **right on the device, no computer needed**, to unlock hidden features: Dynamic Island on models without it, Siri AI / Apple Intelligence, Always-On Display, tap to wake, Action Button, Camera Control, Stage Manager and iPad features, charge limit, boot chime and more. Both are in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating themselves whenever a new official version comes out.

### GestaltEdit (by frs0n)
[github.com/frs0n/GestaltEdit](https://github.com/frs0n/GestaltEdit) — capability presets (Siri AI, Dynamic Island, display, iPad features), a full searchable field editor for any MobileGestalt key, and automatic backups showing before-and-after changes. Needs **iOS/iPadOS 27.0+** with Developer Mode on.

### GestaltX (by huamidev)
[github.com/huami1314/GestaltX](https://github.com/huami1314/GestaltX) — device presets, region-code tweaks, a CacheExtra field editor, verified backups, plus extras: .tendies wallpapers, app launch images and system sounds. On-device editing works on **iOS/iPadOS 27.0–27.3 beta 1** (27.3 beta 2+ blocks the access; on 26.x it only edits local .plist files). When signing, enable **App Groups** if SideStore asks.

### How to install them
1. Add my source in SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Search **GestaltEdit** or **GestaltX** and install.
3. Open it, **make a backup first**, then apply the presets you want.

### ⚠️ Important
MobileGestalt is internal system configuration. A bad value can break iPhone features and even force a restore. Back up before touching anything, change one thing at a time, don't touch what you don't understand, and never edit with two apps at once. An iOS update can wipe the changes.

## ✨ Facet: deep iOS customization without a jailbreak

[github.com/huami1314/Facet](https://github.com/huami1314/Facet) — from huamidev, the creator of GestaltX. Open source (GPL-3.0) and free. It unlocks hidden system settings on **iOS 26.0–27.4 beta** (or TrollStore), no App Group or pairing file needed, and it's in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), updating itself whenever a new official version comes out.

### What it can do
- **Camera switches**: Smart Framing (the camera follows and centers you by itself), Cinematic audio mixing, TrueVideo, live histogram, telephoto picture-in-picture, pro viewfinder indicators and dual front & rear video
- **Liquid Glass**: remove the black shadows and bright specular borders, classic Dock blur, flat icons, opacity fine-tuning
- **AirDrop**: permanent "Everyone" mode, no 10-minute revert back to Contacts Only
- **Apple Watch pairing**: pair an iPhone and Watch across versions that normally can't pair, keeping your Watch data (it does not add watch faces)
- **Home Screen & system**: custom app icons and badges, status bar overrides (carrier, signal in dBm, seconds in the time), CarPlay wallpapers, Wallet card faces, passcode keypad themes, Safari without the 500-tab limit, call recording tones and Control Center widgets
- **Backups**: automatic backups with one-tap restore on almost everything

### How to install it
1. Add my source in SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Search **Facet** and install it (or download the .ipa from [github.com/huami1314/Facet/releases](https://github.com/huami1314/Facet/releases) and import it into SideStore, AltStore or LiveContainer).
3. Open it, pick a tool and tap **Apply**. Camera and Safari switches apply when you close and reopen that app; others ask for **Refresh SpringBoard**.

### ⚠️ Important
Facet touches internal system configuration. Turn on features from other models **one at a time and with a backup**: a switch your hardware doesn't support may do nothing or break something — turning on Apple Intelligence on an unsupported model once left an iPhone with no microphone and no Siri, and forced a full restore. If something goes wrong, turn the switch off, tap **Apply** and reopen the app to revert it. Personal Photographer needs Apple Intelligence, so on a regular iPhone 15 it won't really work.

## 🧰 More tools in my source

Three more open-source tools from the same world, all in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json) and updating themselves:

- **LiveContainer** ([LiveContainer/LiveContainer](https://github.com/LiveContainer/LiveContainer)) — runs .ipa apps inside itself, so dozens of apps use a single signing slot and the free account's 3-app limit stops mattering. Combined LiveContainer+SideStore is the setup from the guide above. Official source: `https://github.com/LiveContainer/LiveContainer/releases/download/1.0/apps.json`
- **Feather** ([khcrysalis/Feather](https://github.com/khcrysalis/Feather), by Samara) — signs and installs .ipa files right on the iPhone, and browses AltStore-compatible sources. It signs with your own Apple Developer certificate (.p12 + provisioning profile); without one it can't install, and certificates from shady pages get revoked. Official source: `https://raw.githubusercontent.com/khcrysalis/Feather/main/app-repo.json`
- **UTM** ([utmapp/UTM](https://github.com/utmapp/UTM), by osy) — full virtual machines on iPhone and iPad: Windows, Linux and more, emulating x86_64, ARM64, RISC-V and 30+ architectures with QEMU. This build uses JIT, so enable it with StikDebug for real speed. Official source: `https://alt.getutm.app`
- **Yattee** ([yattee/yattee](https://github.com/yattee/yattee)) — privacy-focused open-source video player: watch YouTube and other platforms through public instances, no Google account, no tracking, with Picture in Picture, background audio and SponsorBlock.
- **VLC** ([videolan/vlc-ios](https://github.com/videolan/vlc-ios)) — the most famous media player in the world, official VideoLAN build: plays almost any video or audio format, with WiFi transfer and subtitles.
- **iSH** ([ish-app/ish](https://github.com/ish-app/ish)) — a full Linux (Alpine) terminal on your iPhone, no jailbreak: apk packages, ssh, python, git and console tools.
- **SideStore** ([SideStore/SideStore](https://github.com/SideStore/SideStore)) — the most famous alternative store for iPhone: sideload .ipa apps on-device, no computer after the first setup. This source lives inside it.
- **AltStore** ([rileytestut/AltStore](https://github.com/rileytestut/AltStore)) — the original alternative store by Riley Testut, where SideStore was born.
- **SparseBox** ([khanhduytran0/SparseBox](https://github.com/khanhduytran0/SparseBox)) — stores app data outside the app folder, so you can deactivate one app and activate another without losing anything.
- **Erosion** ([jailbreakdotparty/Erosion](https://github.com/jailbreakdotparty/Erosion)) — iOS customization toolbox: hidden features like Audio Mix, Always-On and Stage Manager. Careful: editing MobileGestalt can break things.
- **JT Files** ([Zeus-JT/jt-files](https://github.com/Zeus-JT/jt-files)) — my first iOS app: share files over local WiFi, no cables, no internet.

Install any of them the same way: add my source in SideStore, search the app, install.

## 🐦 Flappy Bird

The legendary game is back: an open-source revival by Brandon Plank, recommended in SideStore's official community source. Tap to flap, dodge the pipes, survive as long as you can — no accounts, no weird ads.

Install it from my source with SideStore or LiveContainer and play. It's a community recreation, not the original 2014 app.

## 🎮 Game emulators in my source

Six open-source emulators, all in [my source](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json) and updating themselves. You bring your own games (ROMs) — the source includes no games.

- **Delta** ([rileytestut/Delta](https://github.com/rileytestut/Delta), by Riley Testut) — the all-in-one retro emulator: NES, SNES, Nintendo 64, Game Boy, GBA and Nintendo DS, with custom controller skins and Bluetooth controllers. Also free on the App Store.
- **DolphiniOS** ([OatmealDome/dolphin-ios](https://github.com/OatmealDome/dolphin-ios)) — GameCube and Wii on iPhone and iPad (public beta). Enable JIT with StikDebug for full speed; without it, it runs at about half speed.
- **PPSSPP** ([hrydgard/ppsspp](https://github.com/hrydgard/ppsspp)) — the PSP emulator, in HD with save states and Bluetooth controllers. JIT via StikDebug helps heavy games.
- **Provenance** ([Provenance-Emu/Provenance](https://github.com/Provenance-Emu/Provenance)) — dozens of consoles with RetroArch cores: Atari, Genesis, PlayStation, Dreamcast, GameCube and more, with artwork library and iCloud sync. Heads up: the .ipa is about 1 GB. Official source: `https://provenance-emu.com/apps.json`
- **MeloNX** ([melonx.org](https://melonx.org)) — Nintendo Switch emulator based on Ryujinx. Requires JIT (enable it with StikDebug, also in my source) and the increased memory limit; with a free Apple ID there is an experimental method, and it runs best on iPhone 15 Pro or newer. You need your own keys, firmware and games from your own Switch.
- **RetroArch** ([libretro/RetroArch](https://github.com/libretro/RetroArch)) — the most famous retro emulation platform in the world, official Libretro build with dozens of cores. Heads up: the .ipa is about 461 MB.

Install any of them the same way: add my source in SideStore, search the emulator, install, and import your games.

---

## 📊 GitHub stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Zeus-JT&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Zeus-JT&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=Zeus-JT&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

---

<div align="center">

*"If it doesn't work, build it yourself."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" width="100%" />

</div>

---

<div align="center">

# 🇪🇸 Versión en español

</div>


## 🧭 Qué hay en este perfil
- [📱 Empieza aquí: guía de SideStore + LiveContainer](#-sidestore--livecontainer-qué-son-y-cómo-instalarlos) — instala esto primero, aquí empieza todo
- [🚀 Proyecto destacado](#-proyecto-destacado-mi-propio-servidor-anisette) — mi servidor Anisette, mi lista de servidores y mi fuente de apps
- [🗂️ WQ Files](#️-wq-files-explora-los-datos-de-tus-apps) — explora los datos de tus apps
- [🖥️ Henge](#️-henge-macos-en-tu-iphone) — macOS en tu iPhone
- [⚡ StikDebug](#-stikdebug-activa-el-jit-desde-tu-iphone) — activa el JIT desde tu iPhone
- [📦 iPadn](#-ipadn-recupera-apps-removidas-de-la-app-store) — recupera apps removidas de la App Store
- [🤖 Andarium](#-andarium-android-completo-en-tu-iphone) — Android completo en tu iPhone
- [🛠️ GestaltEdit y GestaltX](#️-gestaltedit-y-gestaltx-activa-funciones-ocultas-del-iphone) — activa funciones ocultas del iPhone
- [✨ Facet](#-facet-personalización-profunda-de-ios-sin-jailbreak) — personalización profunda: cámara, Liquid Glass, AirDrop permanente
- [🧰 Más herramientas](#-más-herramientas-en-mi-fuente) — LiveContainer, Feather, UTM, Yattee, VLC, iSH, SideStore, AltStore, SparseBox y Erosion
- [🐦 Flappy Bird](#-flappy-bird-1)
- [🎮 Emuladores de juegos](#-emuladores-de-juegos-en-mi-fuente) — Delta, DolphiniOS, PPSSPP, Provenance, MeloNX y RetroArch

## 👋 Sobre mí

¡Hola! Soy **Jeremy**, estudiante y entusiasta de la tecnología de la **República Dominicana** 🇩🇴.

Me gusta descubrir cómo funcionan las cosas por dentro, especialmente iOS, el sideloading y los servicios autoalojados. Cuando los servidores públicos me fallaban a cada rato, dejé de depender de ellos y construí el mío. Esa es más o menos mi filosofía: **si no funciona, lo construyo yo mismo.**

- 🔧 Actualmente experimentando con **SideStore / LiveContainer** y servidores Anisette
- ☁️ Autoalojando en **Render** + **GitHub**
- 🎬 Haciendo **YouTube Shorts** explicativos en español
- 🌱 Aprendiendo un poco de todo, un proyecto a la vez
- 💬 Pregúntame sobre sideloading, trucos de iOS o autoalojamiento gratis

## 🚀 Proyecto destacado: mi propio servidor Anisette

**De dónde salió:** SideStore me daba el **error 503** a cada rato y los servidores públicos estaban caídos o lentísimos. Estaba harto de depender de los servidores públicos porque siempre fallan. Así que hice el mío.

**Cómo lo construí:**
- 🍴 Hice un fork de **[fdkevin0/anisette-server-rs](https://github.com/fdkevin0/anisette-server-rs)**, un servidor Anisette V1/V3 en Rust con backends ADI de Android, macOS y Windows
- ☁️ Lo desplegué **gratis en Render** como servicio Docker (backend macOS, modo V3 sin estado), con mi propia dirección
- 📋 Alojé mi lista personal de servidores aquí mismo en GitHub ([jt-server-list](https://github.com/Zeus-JT/jt-server-list)), con mi servidor en primer lugar y los públicos oficiales debajo

**La parte difícil:** mi SideStore es una **nightly de LiveContainer + SideStore** y el inicio de sesión fallaba con `InvalidIdentifier`. El servidor solo aceptaba el identificador en un formato estricto y mi nightly lo manda diferente: los servidores públicos lo aceptan, este no.

**Mi arreglo:** modifiqué `crates/anisette/src/protocol.rs` en mi fork para que el servidor acepte el identificador igual que los servidores públicos, lo redesplegué desde mi propio GitHub y SideStore por fin entró. ✅

### 📖 ¿Quieres el tuyo? Aquí está la guía

Solo necesitas una cuenta gratuita de **GitHub** y una de **Render**:

1. **Haz un fork** de [fdkevin0/anisette-server-rs](https://github.com/fdkevin0/anisette-server-rs) en GitHub. Si tu SideStore es nightly y te sale `InvalidIdentifier`, modifica `crates/anisette/src/protocol.rs` en tu fork como hice yo.
2. En **Render**, crea un **Web Service** conectado a tu fork: runtime **Docker**, plan **Free**.
3. Pon estas variables de entorno:
   - `ANISETTE_BACKEND=macos`
   - `ANISETTE_LISTEN=0.0.0.0:10000`
   - `ANISETTE_V3_ONLY=true`
   - Health check: `/v3/client_info`
4. Cuando Render te dé tu dirección (`tu-servidor.onrender.com`), crea un repo en tu GitHub con un archivo `servers.json` apuntando a tu servidor:
   ```json
   [
     {
       "name": "Mi Servidor",
       "address": "https://tu-servidor.onrender.com",
       "kind": 2
     }
   ]
   ```
5. En **SideStore**: pega el enlace crudo de ese `servers.json` en **Anisette Servers > Server List URL**, refresca la lista y selecciona tu servidor.
6. Apaga **On-Device Anisette** (Settings > User Customizations) y apaga **Auto Rotation**.
7. En **Client Config > Remote Server Sync**: toca **Fetch** y luego **Save as Overrides**.
8. Toca **Reset adi.pb** (sin conservar headers), cierra SideStore por completo, ábrelo e inicia sesión. 🎉

### ⏰ Bonus: despiértalo automáticamente con un atajo

El plan gratis de Render se duerme tras ~15 minutos sin uso y tarda como un minuto en despertar; SideStore no espera tanto y el refresco puede fallar. Se resuelve con un atajo de iOS:

1. Abre **Atajos** y crea uno nuevo, por ejemplo **Refrescar SideStore**.
2. Añade **Obtener contenido de URL** con `https://tu-servidor.onrender.com/v3/client_info`: eso despierta el servidor.
3. Añade **Esperar**: **60 segundos**.
4. Añade la acción **Refresh All Apps** de SideStore.
5. Opcional pero recomendado: en **Automatización**, ejecútalo a diario a una hora en que tu iPhone esté en Wi-Fi con LocalDevVPN activo, en modo **Ejecutar inmediatamente**.

Así tu servidor despierta primero y SideStore refresca sin fallar. Nada de depender de servidores públicos. 💪

> 📲 **Mi atajo:** yo desarrollé [Refresh SideStore](https://www.icloud.com/shortcuts/dfcc085b5ee5484593afb1f83e88ed79) y lo ejecuto con una automatización diaria a las **7:00 p. m.**: despierta mi servidor y refresca mis apps solo.

---

### 📦 [jt-source](https://github.com/Zeus-JT/jt-source)

Mi propia fuente de apps para SideStore, LiveContainer y AltStore. **Cómo agregarla:** en SideStore/AltStore ve a **Fuentes > + > Añadir manualmente** y pega este enlace (igual en LiveContainer, en Fuentes):

`https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`

### 🎵 Apps que uso

- **[EeveeSpotify](https://github.com/SideloadLabs/EeveeSpotifyReincarnated)**: el tweak de Spotify que uso en mi iPhone (ahora mismo en la v7.5.0)

## 📱 SideStore + LiveContainer: qué son y cómo instalarlos

Esta es la configuración que uso todos los días, explicada con detalle.

### ¿Qué es SideStore?
[SideStore](https://github.com/SideStore/SideStore) es una tienda de apps de código abierto para iPhone y iPad que te permite instalar archivos `.ipa` (los archivos de las apps de iOS) con tu propio Apple ID, sin jailbreak. Es un fork de AltStore, pero con una gran diferencia: después de la primera instalación con computadora, funciona **completamente desde el iPhone**: instala y refresca las apps él solo usando una VPN local (LocalDevVPN) y un servidor Anisette. Con un Apple ID gratis puedes tener hasta **3 apps** instaladas así a la vez, y hay que refrescarlas cada **7 días** (SideStore lo hace automático si lo dejas).

### ¿Qué es LiveContainer?
[LiveContainer](https://github.com/khanhduytran0/LiveContainer) es una app que **ejecuta otras apps dentro de ella**, sin instalarlas de verdad. Eso rompe el límite de 3 apps: puedes guardar decenas de apps `.ipa` dentro de LiveContainer y todas cuentan como **una sola**. La versión combinada, **LiveContainer + SideStore**, mete SideStore dentro de LiveContainer, así todo el conjunto usa un solo espacio y te quedan los otros dos libres. Eso es justo lo que uso yo: una nightly de LiveContainer + SideStore.

### De dónde salen (repos oficiales y archivos IPA)
- **SideStore:** [github.com/SideStore/SideStore](https://github.com/SideStore/SideStore) — el IPA está en sus [Releases](https://github.com/SideStore/SideStore/releases)
- **LiveContainer:** [github.com/khanhduytran0/LiveContainer](https://github.com/khanhduytran0/LiveContainer) — el `LiveContainer+SideStore.ipa` está en sus [Releases](https://github.com/khanhduytran0/LiveContainer/releases)
- **iloader:** [github.com/nab138/iloader](https://github.com/nab138/iloader) / [iloader.app](https://iloader.app) — el programa de computadora que instala todo
- **LocalDevVPN / WireGuard:** la VPN local que SideStore necesita para instalar y refrescar apps desde el iPhone. LocalDevVPN ya no está en la App Store, así que usa la app gratuita **WireGuard** con el perfil de configuración de LocalDevVPN de la documentación de SideStore
- **Documentación:** [docs.sidestore.io](https://docs.sidestore.io)

Descarga solo de estos lugares oficiales. Las páginas raras de "SideStore IPA" son la forma en que la gente termina con malware o pierde su Apple ID.

### Método 1: instalar con computadora usando iloader (primera instalación recomendada)
Necesitas: una computadora Windows, Mac o Linux, un cable USB y tu Apple ID (uno gratis sirve).

1. En la computadora, instala **iloader** desde su repo oficial de arriba. En Windows, instala también **iTunes** (iloader necesita sus drivers).
2. En el iPhone, instala **WireGuard** desde la App Store (LocalDevVPN ya no está disponible ahí), importa el perfil de configuración de LocalDevVPN desde la documentación de SideStore y activa la VPN.
3. Conecta el iPhone a la computadora con el cable y toca **Confiar** en el iPhone.
4. Abre **iloader**, toca **Add Account +** e inicia sesión con tu Apple ID.
5. Selecciona tu iPhone en **Devices**.
6. En **Installers**, elige **LiveContainer + SideStore (Stable)** — o solo **SideStore (Stable)** si no quieres LiveContainer. iloader lo firma, lo instala y coloca el archivo de emparejamiento automáticamente.
7. En el iPhone, ve a **Configuración > General > VPN y gestión de dispositivos** y confía en el certificado de desarrollador.
8. Abre **LiveContainer** (o SideStore), inicia sesión con el mismo Apple ID y deja que refresque. Listo: desde ahí instalas y actualizas apps desde el mismo iPhone, sin computadora.

### Método 2: instalar apps desde el mismo iPhone (con SideStore ya instalado)
- **Desde una fuente:** en SideStore ve a **Fuentes > + > Añadir manualmente**, pega el enlace de la fuente (por ejemplo [la mía](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json)) e instala apps desde ahí, con actualizaciones.
- **Desde un archivo IPA:** descarga el `.ipa` en el iPhone (desde los Releases oficiales del desarrollador en GitHub) y en SideStore ve a **My Apps > +** y selecciona el archivo. En LiveContainer, toca **+** y selecciona el `.ipa` para ejecutarlo dentro del contenedor.
- **Refresco:** mantén activa la VPN de WireGuard (LocalDevVPN) y deja que SideStore refresque tus apps antes de que se cumplan los 7 días. Yo automaticé el mío con un atajo que corre todos los días a las 7:00 p. m.

### Mi toque personal
Los servidores Anisette públicos me fallaban a cada rato con el error 503, así que construí mi propio servidor, mi propia lista de servidores y mi propia fuente de apps: están todos en los proyectos de arriba. Si no funciona, lo construyo yo mismo. 💪

## 🗂️ WQ Files: explora los datos de tus apps

[WQ Files](https://github.com/kolbicz/WQFiles), de kolbicz, es un explorador de archivos de código abierto que te deja ver los **datos internos de tus apps** — archivos, cachés y documentos que iOS normalmente esconde — sin jailbreak. Perfecto para limpiar cachés que se comen tu almacenamiento, respaldar datos de una app o simplemente ver qué hay dentro. Está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose solo cada vez que sale una versión oficial nueva.

### Cómo instalarlo
1. Agrega mi fuente en SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Busca **WQ Files** e instálalo.
3. Al firmar, activa **App Groups** si SideStore lo pide: los necesita para llegar a los datos de las otras apps.

### Importante
- Puedes ver, copiar, editar y borrar archivos de otras apps. Borrar o cambiar lo que no debes puede romper una app o perder sus datos: respalda primero y no toques lo que no reconozcas.

## 🖥️ Henge: macOS en tu iPhone

[Henge](https://github.com/Leviidev/Henge), de Leviidev, corre **macOS en iPhone y iPad** con su propio emulador. Descarga la imagen oficial de Apple e instala macOS directo en el dispositivo, sin necesitar una Mac. Safari y Discord funcionan, el portapapeles y una carpeta compartida trabajan entre macOS y tu dispositivo, y la pantalla actúa como un Magic Trackpad 2 con los gestos de macOS. También está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), y ahí se actualiza solo cada vez que sale una versión oficial nueva.

### ¿Para qué sirve?
Para experimentar, aprender macOS, correr apps de Mac donde sea y, siendo honestos, para presumir. Es emulación, así que corre más lento que una Mac de verdad, sobre todo al iniciar sesión. No es para trabajo pesado.

### Requisitos
- iOS 17 o posterior, chip A14 o M1 o más nuevo
- **JIT activado** (abajo te explico cómo)
- Unos **43 GB libres** para la instalación completa — menos con macOS Sonoma (descarga de 14.1 GB) o Ventura (12.3 GB)

### Cómo instalarlo
1. Agrega mi fuente en SideStore (**Fuentes > + > Añadir manualmente**): `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json` — o la fuente oficial de Henge: `https://raw.githubusercontent.com/Leviidev/Henge/main/repo.json`
2. Instala **Henge** desde la fuente.
3. Activa el JIT (siguiente sección) **antes** de arrancar tu primera Mac.
4. Abre Henge, ve a la pestaña **Install**, elige una versión de macOS (Sonoma o Ventura si andas corto de espacio) y deja que descargue e instale.
5. Arranca tu Mac, inicia sesión y usa la pantalla como trackpad.

### Cómo activar el modo JIT
El JIT (compilación justo a tiempo) es lo que hace que el emulador sea lo bastante rápido para usarse. Sin JIT, Henge no corre una Mac como debe. Opciones:
- **StikJIT (integrado en Henge, iOS 26 o posterior):** abre Henge y toca **Turn On JIT** en la pestaña Install. Usa la VPN local (WireGuard con el perfil de LocalDevVPN) para conectarse consigo mismo, sin computadora.
- **StikDebug:** instala StikDebug, emparéjalo con tu iPhone una vez usando una computadora, y úsalo para activar el JIT de Henge antes de abrir tu Mac.
- **TrollStore o jailbreak:** si tienes alguno, el JIT funciona directo, sin pasos extra.

Consejo: activa el JIT cada vez antes de arrancar una sesión de Mac, y mantén la VPN activa mientras se conecta.

## ⚡ StikDebug: activa el JIT desde tu iPhone

[StikDebug](https://github.com/StikDebug/StikDebug) es un depurador y **activador de JIT** de código abierto para iOS 17.4 o posterior. El JIT (compilación justo a tiempo) es lo que hace que los emuladores y las apps pesadas corran rápido; iOS normalmente lo bloquea, pero StikDebug lo activa **desde el mismo iPhone**, sin computadora cada vez. Es la pieza que necesitan apps como Henge y los emuladores de juegos para funcionar bien. También está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose solo cada vez que sale una versión oficial nueva. Fuente oficial: `https://stikdebug.xyz/index.json` (ya no está en la App Store).

### Cómo instalarlo y configurarlo
1. Instala **StikDebug** desde mi fuente (o desde su fuente oficial de arriba) en SideStore.
2. **Archivo de emparejamiento (una sola vez):** conecta tu iPhone a una computadora, abre **iloader**, ve a **Manage Pairing File** y toca **Place** junto a StikDebug. Ese archivo es lo que permite que StikDebug le hable a iOS como una computadora de confianza.
3. **VPN loopback:** en StikDebug ve a **Settings > Set Up Loopback VPN** e importa el perfil (sing-box MT). LocalDevVPN ya no está en la App Store; también sirve WireGuard con el perfil.
4. **Activar el JIT:** abre StikDebug, toca **Enable JIT** y elige la app. Se abre con el JIT activado.
5. **En LiveContainer:** en sus ajustes elige StikDebug como activador de JIT y activa **Launch with JIT** en cada app que lo necesite.

Ojo: la app que aceleres debe soportar JIT (entitlement `get-task-allow`). En iOS 26 algunas apps necesitan además un script de JIT; StikDebug trae scripts para las apps conocidas y los asigna solo.

## 📦 iPadn: recupera apps removidas de la App Store

[iPadn](https://github.com/mengangs/ipadn), de mengangs, busca, descarga e instala **las apps que ya son tuyas**. Su superpoder: las apps que fueron **removidas de la App Store** — si ya descargaste una app antes con tu Apple ID, iPadn la busca por su App ID o por nombre y la vuelve a descargar, aunque ya no esté a la venta. También descarga **versiones antiguas** de tus apps, compara precios entre países y maneja betas de TestFlight. Gratis, código abierto (GPL-2.0) y sin anuncios. Está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose solo cada vez que sale una versión oficial nueva. Fuente oficial: `https://raw.githubusercontent.com/mengangs/ipadn/main/altstore-source.json`

### Cómo se usa
1. Instala **iPadn** desde mi fuente (o desde su fuente oficial de arriba) en SideStore.
2. Inicia sesión con el Apple ID con el que descargaste tus apps originalmente.
3. Busca la app por nombre o por su App ID, elige la versión que quieras y descárgala.
4. Instálala desde la misma iPadn.

### Importante
- Solo funciona con apps que **ya adquiriste** con tu cuenta. No regala apps pagas ni salta la verificación de Apple, y si Apple retiró la descarga por completo, no hay forma de recuperarla.
- Como pide tu Apple ID, descárgalo solo de canales oficiales (su GitHub o mi fuente). Hay sitios falsos haciéndose pasar por iPadn para robar cuentas.
- El repo público quedó archivado en la v2.3.5; las versiones nuevas salen primero en su Telegram oficial, @ipadn_official.

## 🤖 Andarium: Android completo en tu iPhone

[Andarium](https://github.com/imxieyi/Kernarium), de imxieyi, corre **Android 17 (LineageOS 24) dentro de iOS**: un kernel Linux real corriendo nativo, con los gráficos por Metal. No es una página web ni una imitación: es Android de verdad, con apps de Android de verdad, en tu iPhone o iPad. Estuvo en la App Store, pero Apple lo removió por replicar un sistema operativo Android, así que ahora solo se instala por sideload. Gratis y código abierto (GPL-2.0). Está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose solo cada vez que sale una versión oficial nueva. Fuente oficial: `https://raw.githubusercontent.com/imxieyi/Kernarium/main/sideload/source.json`

### Requisitos
- **iOS 26 o posterior**, iPhone o iPad con chip A14/M1 o más nuevo.
- El .ipa pesa como **1.3 GB**: ten espacio libre y buena conexión para bajarlo.

### Cómo instalarlo
1. Agrega mi fuente en SideStore (o su fuente oficial de arriba).
2. Busca **Andarium** e instálalo.
3. Ábrelo y deja que prepare Android la primera vez.

### Rendimiento y JIT
- Funciona sin JIT, pero con JIT rinde **más del doble**. Para activarlo: asigna el script universal a Andarium en StikDebug una sola vez, abre Andarium desde StikDebug y toca **Turn on JIT** en Performance.
- Ojo: las apps Android de 32 bits van mucho más lentas con JIT; si las usas, déjalo apagado.
- Con Apple ID gratis, Android tiene menos RAM (SideStore no conserva el límite de memoria aumentado por defecto; AltStore 2.2+ sí).

## 🛠️ GestaltEdit y GestaltX: activa funciones ocultas del iPhone

**MobileGestalt** es el archivo donde iOS guarda qué funciones soporta tu equipo. Estos dos editores de código abierto lo cambian **desde el mismo dispositivo, sin computadora**, para activar funciones ocultas: Isla Dinámica en modelos sin ella, Siri AI / Apple Intelligence, pantalla siempre activa, tocar para despertar, Botón de Acción, Camera Control, Stage Manager y funciones de iPad, límite de carga, sonido de encendido y más. Ambos están en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose solos cada vez que sale una versión oficial nueva.

### GestaltEdit (de frs0n)
[github.com/frs0n/GestaltEdit](https://github.com/frs0n/GestaltEdit) — presets de funciones (Siri AI, Isla Dinámica, pantalla, funciones de iPad), editor completo para buscar y cambiar cualquier clave del MobileGestalt, y respaldos automáticos con el antes y el después de cada cambio. Necesita **iOS/iPadOS 27.0+** con el Modo Desarrollador activado.

### GestaltX (de huamidev)
[github.com/huami1314/GestaltX](https://github.com/huami1314/GestaltX) — presets de dispositivo, ajustes de código de región, editor de campos CacheExtra, respaldos verificados, y extras: fondos .tendies, imágenes de lanzamiento de apps y sonidos del sistema. La edición en el dispositivo funciona en **iOS/iPadOS 27.0–27.3 beta 1** (la 27.3 beta 2+ bloquea el acceso; en 26.x solo edita archivos .plist locales). Al firmar, activa **App Groups** si SideStore lo pide.

### Cómo instalarlos
1. Agrega mi fuente en SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Busca **GestaltEdit** o **GestaltX** e instálalo.
3. Ábrelo, **haz un respaldo primero** y aplica los presets que quieras.

### ⚠️ Importante
MobileGestalt es configuración interna del sistema. Un valor malo puede romper funciones del iPhone y hasta obligar a restaurarlo. Respalda antes de tocar nada, cambia una cosa a la vez, no toques lo que no entiendas y nunca edites con dos apps a la vez. Una actualización de iOS puede borrar los cambios.

## ✨ Facet: personalización profunda de iOS sin jailbreak

[github.com/huami1314/Facet](https://github.com/huami1314/Facet) — de huamidev, el creador de GestaltX. Código abierto (GPL-3.0) y gratis. Desbloquea ajustes ocultos del sistema en **iOS 26.0–27.4 beta** (o TrollStore), sin App Group ni archivo de emparejamiento, y está en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json), actualizándose sola cada vez que sale una versión oficial nueva.

### Qué puede hacer
- **Interruptores de cámara**: Smart Framing (la cámara te sigue y te centra sola), Cinematic audio mixing, TrueVideo, histograma en vivo, picture-in-picture del telefoto, indicadores profesionales y video dual frontal/trasero
- **Liquid Glass**: quitar las sombras negras y los bordes brillantes, Dock con blur clásico, iconos planos y ajustar la opacidad
- **AirDrop**: modo «Todos» permanente, sin que se revierta a Solo contactos a los 10 minutos
- **Emparejar Apple Watch**: empareja un iPhone y un Watch entre versiones que normalmente no se pueden emparejar, sin perder los datos del Watch (no agrega esferas)
- **Pantalla de inicio y sistema**: iconos personalizados y badges de apps, barra de estado (operador, señal en dBm, segundos en la hora), fondos de CarPlay, caras de tarjetas de Wallet, tema del teclado de código, Safari sin límite de 500 pestañas, tonos de grabación de llamada y widgets de Control Center
- **Respaldos**: respaldos automáticos y restauración con un toque en casi todo

### Cómo instalarla
1. Agrega mi fuente en SideStore: `https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json`
2. Busca **Facet** e instálala (o baja el .ipa de [github.com/huami1314/Facet/releases](https://github.com/huami1314/Facet/releases) e impórtalo en SideStore, AltStore o LiveContainer).
3. Ábrela, elige la herramienta y toca **Apply**. Los interruptores de Cámara y Safari aplican al cerrar y reabrir esa app; otros piden **Refresh SpringBoard**.

### ⚠️ Importante
Facet toca configuración interna del sistema. Activa las funciones de otros modelos **de una en una y con respaldo**: un interruptor que tu hardware no soporta puede no hacer nada o romper algo — activar Apple Intelligence en un modelo sin soporte ya dejó un iPhone sin micrófono ni Siri y obligó a formatearlo. Si algo falla, apaga el interruptor, toca **Apply** y reabre la app para revertir. Personal Photographer necesita Apple Intelligence, así que en un iPhone 15 normal no va a funcionar de verdad.

## 🧰 Más herramientas en mi fuente

Tres herramientas más de código abierto del mismo mundo, todas en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json) y actualizándose solas:

- **LiveContainer** ([LiveContainer/LiveContainer](https://github.com/LiveContainer/LiveContainer)) — corre apps .ipa dentro de sí mismo, así que decenas de apps usan un solo espacio de firma y el límite de 3 apps de la cuenta gratis deja de importar. LiveContainer+SideStore combinado es la configuración de la guía de arriba. Fuente oficial: `https://github.com/LiveContainer/LiveContainer/releases/download/1.0/apps.json`
- **Feather** ([khcrysalis/Feather](https://github.com/khcrysalis/Feather), de Samara) — firma e instala archivos .ipa desde el mismo iPhone, y explora fuentes compatibles con AltStore. Firma con tu propio certificado de Apple Developer (.p12 + perfil de aprovisionamiento); sin certificado no puede instalar, y los certificados de páginas raras se revocan. Fuente oficial: `https://raw.githubusercontent.com/khcrysalis/Feather/main/app-repo.json`
- **UTM** ([utmapp/UTM](https://github.com/utmapp/UTM), de osy) — máquinas virtuales completas en iPhone y iPad: Windows, Linux y más, emulando x86_64, ARM64, RISC-V y más de 30 arquitecturas con QEMU. Esta versión usa JIT, así que actívalo con StikDebug para que rinda de verdad. Fuente oficial: `https://alt.getutm.app`
- **Yattee** ([yattee/yattee](https://github.com/yattee/yattee)) — reproductor de video de código abierto enfocado en privacidad: mira YouTube y otras plataformas por instancias públicas, sin cuenta de Google y sin rastreo, con Picture in Picture, audio en segundo plano y SponsorBlock.
- **VLC** ([videolan/vlc-ios](https://github.com/videolan/vlc-ios)) — el reproductor multimedia más famoso del mundo, versión oficial de VideoLAN: reproduce casi cualquier formato de video o audio, con transferencia por WiFi y subtítulos.
- **iSH** ([ish-app/ish](https://github.com/ish-app/ish)) — terminal de Linux (Alpine) completa en tu iPhone, sin jailbreak: paquetes apk, ssh, python, git y herramientas de consola.
- **SideStore** ([SideStore/SideStore](https://github.com/SideStore/SideStore)) — la tienda alternativa más famosa para iPhone: instala apps .ipa en el propio dispositivo, sin computadora después de la instalación inicial. Esta fuente vive dentro de ella.
- **AltStore** ([rileytestut/AltStore](https://github.com/rileytestut/AltStore)) — la tienda alternativa original de Riley Testut, de donde nació SideStore.
- **SparseBox** ([khanhduytran0/SparseBox](https://github.com/khanhduytran0/SparseBox)) — guarda datos de apps fuera de su carpeta, para desactivar una y activar otra sin perder nada.
- **Erosion** ([jailbreakdotparty/Erosion](https://github.com/jailbreakdotparty/Erosion)) — caja de herramientas para personalizar iOS: funciones ocultas como Audio Mix, Always-On y Stage Manager. Cuidado: tocar MobileGestalt puede romper cosas.
- **JT Files** ([Zeus-JT/jt-files](https://github.com/Zeus-JT/jt-files)) — mi primera app para iOS: comparte archivos por WiFi local, sin cables ni internet.

Instala cualquiera igual: agrega mi fuente en SideStore, busca la app e instálala.

## 🐦 Flappy Bird

El juego legendario de vuelta: un revival de código abierto de Brandon Plank, recomendado en la fuente comunitaria oficial de SideStore. Toca para aletear, esquiva las tuberías y aguanta lo más que puedas, sin cuentas ni anuncios raros.

Instálalo desde mi fuente con SideStore o LiveContainer y a jugar. Es una recreación de la comunidad, no la app original de 2014.

## 🎮 Emuladores de juegos en mi fuente

Seis emuladores de código abierto, todos en [mi fuente](https://raw.githubusercontent.com/Zeus-JT/jt-source/main/source.json) y actualizándose solos. Los juegos (ROMs) los pones tú: la fuente no incluye juegos.

- **Delta** ([rileytestut/Delta](https://github.com/rileytestut/Delta), de Riley Testut) — el emulador retro todo-en-uno: NES, SNES, Nintendo 64, Game Boy, GBA y Nintendo DS, con skins de controles y controles Bluetooth. También está gratis en la App Store.
- **DolphiniOS** ([OatmealDome/dolphin-ios](https://github.com/OatmealDome/dolphin-ios)) — GameCube y Wii en iPhone y iPad (beta pública). Activa el JIT con StikDebug para velocidad completa; sin JIT va como a mitad de velocidad.
- **PPSSPP** ([hrydgard/ppsspp](https://github.com/hrydgard/ppsspp)) — el emulador de PSP, en HD con guardado rápido y controles Bluetooth. El JIT de StikDebug ayuda en juegos pesados.
- **Provenance** ([Provenance-Emu/Provenance](https://github.com/Provenance-Emu/Provenance)) — decenas de consolas con núcleos de RetroArch: Atari, Genesis, PlayStation, Dreamcast, GameCube y más, con biblioteca de carátulas y sincronización por iCloud. Ojo: el .ipa pesa como 1 GB. Fuente oficial: `https://provenance-emu.com/apps.json`
- **MeloNX** ([melonx.org](https://melonx.org)) — emulador de Nintendo Switch basado en Ryujinx. Necesita JIT (actívalo con StikDebug, también en mi fuente) y el permiso de memoria aumentada; con Apple ID gratuito hay un método experimental, y rinde mejor en iPhone 15 Pro o más nuevo. Necesitas tus propias keys, firmware y juegos de tu propia Switch.
- **RetroArch** ([libretro/RetroArch](https://github.com/libretro/RetroArch)) — la plataforma de emulación retro más famosa del mundo, versión oficial de Libretro con decenas de núcleos. Ojo: el .ipa pesa unos 461 MB.

Instala cualquiera igual: agrega mi fuente en SideStore, busca el emulador, instálalo e importa tus juegos.

---

<div align="center">

*"Si no funciona, lo construyo yo mismo."*

</div>
