<p align="center"><img src="docs/media/banner.png" width="100%" alt="ADSBLCK beta: ad, tracker and scam blocking for Android and Chrome. Android v0.9.3 beta, Chrome v0.1.1 beta, no root, free"></p>

# ADSBLCK (beta)

**Free ad, tracker and scam blocking for Android (no root) and Chrome.**
This is a public beta: free to download and use. The source code is not published.

| | Download | Status |
|---|---|---|
| Android app | [ADSBLCK-0.9.3-beta.apk](https://github.com/alimahy/ADSBLCK/releases/download/v0.9.3-beta/ADSBLCK-0.9.3-beta.apk) | Beta, Android 8.0 and newer |
| Chrome extension | [ADSBLCK-extension-0.1.1-beta.zip](https://github.com/alimahy/ADSBLCK/releases/download/v0.9.3-beta/ADSBLCK-extension-0.1.1-beta.zip) | Beta, Chrome 120 and newer (Edge and Brave also work) |

<p align="center">
  <a href="docs/media/adsblck-video.mp4"><img src="docs/media/adsblck-preview.gif" width="800" alt="ADSBLCK product film: one switch turns protection on, then the widget, the stats and the Chrome extension"></a>
  <br><sub>▶ <a href="docs/media/adsblck-video.mp4">Watch the full video with sound</a> · the numbers in the video are examples</sub>
</p>

<p align="center">
  <img src="docs/screenshots/1-block.jpg" width="24%" alt="Stops ads before they load: the home screen with protection on">
  <img src="docs/screenshots/2-scam.jpg" width="24%" alt="Spots fake bank addresses: red warning page and notification for a fake PayPal address">
  <img src="docs/screenshots/3-trap.jpg" width="24%" alt="Protection that tests itself: the decoy trap card with Test the trap">
  <img src="docs/screenshots/4-control.jpg" width="24%" alt="Light, Strong or your own rules: the blocklist settings">
</p>

---

## The problem, and how ADSBLCK solves it

Most ad blockers that don't need root work by checking the *names* of sites your apps try to reach. That is light and fast, so ADSBLCK works the same way. But this kind of blocker usually leaves gaps. Here is each gap and what ADSBLCK does about it:

| The problem with most blockers | How ADSBLCK solves it |
|---|---|
| **They block in silence.** A site just doesn't load, and you never learn why. | **It tells you why, in plain words.** *"Fake PayPal address: the address starts with paypal.com, but it really belongs to secure-login.xyz."* Every warning has **Allow** if you trust the site, and **Why?** opens a red page with **Go to the real PayPal**. |
| **Scam lists only know sites that were already reported.** A brand-new fake bank address gets through. | **It spots fake addresses on its own**, before any list knows them: fake brand prefixes (`paypal.com.secure-login.xyz`), a brand plus a bait word (`paypal-account-verify.com`), look-alike characters (`paypa1-login.com`, `rn` for `m`) and letters from other alphabets. |
| **No way to know if protection really works.** A bug or a side path can let things through, and nobody notices. | **The decoy trap.** Every time protection starts, a random decoy is pushed through each of ADSBLCK's exits and must be caught. If it isn't, you're told. [How it works ↓](#the-decoy-trap) |
| **You can't see which app is doing it**, or stop just one app. | **It shows which app asked** for every blocked site, and per-app blocking cuts an app off on Wi-Fi, mobile data or both. New apps can be held until you allow them. |
| **Firewalls send *all* your traffic through the app**, which costs battery and can make the connection hang. | **ADSBLCK only handles site-name lookups.** Per-app blocking works by refusing an app's lookups, so it costs no extra battery and your downloads never pass through it. An app that uses fixed addresses or its own encrypted DNS can get around this ([Known limits](#known-limits-please-read)). |
| **Blockers that read encrypted traffic** ask you to trust them with everything, including your banking. | **ADSBLCK doesn't read your traffic.** The optional browser filter (off by default, browsers only, with a certificate made on your own phone) is a test feature: it doesn't filter page content yet. Banking and other apps are never touched. |
| **Many blockers send lookups unencrypted**, so your Wi-Fi or mobile provider can see every site you visit. | **Encrypted DNS (DoH)** is on by default. If a network blocks it or a server is slow, ADSBLCK switches by itself so the internet keeps working. |
| **Cloud blocking services see every site you visit**, because the blocking happens on their servers. | **Blocking happens on your phone.** Nothing about your browsing is sent to us, and problem reports record error types and counts, never site names. |

## The decoy trap

Most blockers check a site once, at the door. If a bug, a cached answer or a second way out skips that check, nobody notices.

ADSBLCK has **one check at the door and a second check at each of its exits**:

1. **The last line.** Every exit ADSBLCK uses asks the trap before anything leaves: the DNS server, the encrypted DNS route, the browser filter and even answers saved in the cache. A site already known to be dangerous is stopped on the spot. If the trap ever fires, something got past the first check, so you are warned right away.
2. **A decoy proves the trap works.** Each time protection starts, ADSBLCK makes a new random decoy name (like `trap-3f9c1a2b7d4e.invalid`) and pushes it through the exit on purpose. The decoy must be stopped *without opening any network connection*. If it isn't, Problem reports show *"Trap self-test FAILED"*. You can also run this yourself with **Test the trap**.
3. **Answers saved earlier can't slip out.** If a site is marked dangerous after its address was already saved in the cache, the old answer is still stopped.

**Why this is powerful:** protection that tests itself. Every time ADSBLCK starts, the decoy checks that the dangerous-site block holds on each of ADSBLCK's exits. You don't have to hope it does. A gap between the first check and an exit, the kind of bug that would otherwise go unseen, gets found and reported. The decoy name is random and changes every run, so nothing outside the phone can know it in advance.

**What it is not:** the trap doesn't find *new* dangerous sites by itself. That's the job of the lists and the address check. The trap makes sure that once something is marked dangerous, no path *through ADSBLCK* lets it through. A passing self-test means those exits work; it doesn't mean every threat is blocked. It can't see apps that skip ADSBLCK entirely (see Known limits).

**Is it unique?** We searched and haven't found another phone ad blocker that does this. Some DNS services offer test addresses that *you* can look up to check filtering. As far as we know, none tests its own exits automatically with a random decoy at each start. If you know one that does, please open an issue and we'll correct this.

## What the Android app does

- **Blocks ads and trackers** in all apps, using open-source blocklists you choose: built-in (works offline), Light or Strong. The lists update weekly.
- **Dangerous sites:** phishing, scam and malware lists, plus the on-phone fake-address check. You get a notification with the reason, or a red warning page in browsers with **Go to the real site** (the real address comes from ADSBLCK's own list, never from the suspicious site).
- **Decoy trap** with a self-test at every start and a **Test the trap** button.
- **Encrypted DNS (DoH)** to [AdGuard DNS, Cloudflare or Google Public DNS](#dns-servers-you-can-choose). If a network blocks encryption it switches to plain DNS for a minute at a time, so the internet keeps working. During that time the network can see which sites are looked up. Turn on **Encrypted only** in Settings to never use plain DNS (sites then won't load on such networks).
- **Stays fast when a DNS server is slow:** answers are cached, and a backup server from another company is asked if the main one doesn't answer within 0.3 seconds.
- **Per-app control:** see which app tried to load the most trackers. Block an app's lookups on Wi-Fi, mobile data or both, which cuts off almost every app (see Known limits for the exceptions). Hold new apps until you allow them. Skip apps that misbehave.
- **Your own rules:** always allow or always block a site, including its sub-sites.
- **Browser filter** (test feature, off by default, browsers only): with a certificate that ADSBLCK makes on your phone, browsers can show the red warning page for dangerous sites. It doesn't filter page content yet. Banking and other apps are never touched.
- **Keeps itself running:** starts again after a restart if it was on. It repairs the tunnel if it stops, and turns itself off cleanly (with a notice) rather than leave you without internet.
- **Quick Settings tile, home screen widget, and Problem reports** that never record which sites you visit.

**No root needed.** ADSBLCK uses Android's VPN feature only to see site-name lookups on your phone. Your traffic doesn't go to a remote server, and your location and speed don't change.

## DNS servers you can choose

Sites that aren't blocked still need their address looked up. ADSBLCK sends those lookups to one of three well-known public DNS services. You pick it in **Settings**, and the lookups are **encrypted** (DNS over HTTPS) so your Wi-Fi or mobile provider can't read them.

<p>
  <img alt="AdGuard DNS" src="https://img.shields.io/badge/AdGuard_DNS-default-68BC71?style=for-the-badge&logo=adguard&logoColor=white">
  <img alt="Cloudflare 1.1.1.1" src="https://img.shields.io/badge/Cloudflare-1.1.1.1-F38020?style=for-the-badge&logo=cloudflare&logoColor=white">
  <img alt="Google Public DNS" src="https://img.shields.io/badge/Google_Public_DNS-8.8.8.8-4285F4?style=for-the-badge&logo=google&logoColor=white">
</p>

| Service | Plain address | Encrypted address (DoH) | Notes |
|---|---|---|---|
| **AdGuard DNS** (unfiltered) | `94.140.14.140` | `unfiltered.adguard-dns.com` | The default. ADSBLCK does the blocking itself, so the unfiltered service is used |
| **Cloudflare** | `1.1.1.1` | `cloudflare-dns.com` | |
| **Google Public DNS** | `8.8.8.8` | `dns.google` | |

- **A backup from another company:** if your chosen service stops answering, ADSBLCK asks a second service run by a different company, so one outage can't stop your internet.
- **Works on IPv6-only mobile networks:** each service is also reached over IPv6.
- **If a network blocks encryption** (some hotel or work Wi-Fi), ADSBLCK uses plain lookups for a minute, then tries encryption again by itself.

ADSBLCK isn't made by or connected to these companies. Their names and logos belong to their owners.

## What the Chrome extension does

- **Blocks ad and tracker sites** using Chrome's built-in blocking (about 43,000 domains).
- **YouTube:** removes ad data from the player before it plays. A backup layer mutes and skips any ad that still starts, and the anti-adblock popup is removed.
  *Beta:* tested against YouTube's own data, but skipping a live ad hasn't been observed yet.
- **Social sites (Beta, not yet tested on the live sites):** hides sponsored posts on Facebook, Instagram, X, Reddit and LinkedIn.
- **Privacy:** blocks tracking pings to other sites. **Clean links** (opt-in) removes ad click IDs such as `gclid` and `fbclid` from links.
- **Self-check:** when an ad gets past, it records *which part* missed (code names only, never pages or videos), so the rules can be fixed.

## Install

### Android
1. Download `ADSBLCK-0.9.3-beta.apk` from [Releases](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.3-beta).
2. Open it. Android will ask to allow installs from your browser or file manager. Allow it for this install.
   Play Protect may say the app is unknown, because it isn't on Google Play. Choose **Install anyway**.
3. Open ADSBLCK, tap the switch and accept the VPN request.
4. If it says *"Ads aren't being blocked"*: go to Android **Settings › Private DNS** and set it to **Automatic** or **Off**.

Check the file you downloaded. Its SHA-256 is listed on the release page, and the signing certificate is:
`SHA-256 0a:1f:94:d0:da:18:52:7c:26:a6:7d:40:bd:48:43:a0:ba:6f:36:8c:f1:a5:4f:1c:da:58:bf:38:1d:3a:a3:b5`

### Chrome, Edge, Brave
1. Download `ADSBLCK-extension-0.1.1-beta.zip` and unzip it somewhere it will stay.
2. Open `chrome://extensions` (Edge: `edge://extensions`, Brave: `brave://extensions`).
3. Turn on **Developer mode** and click **Load unpacked**. Pick the `ADSBLCK-extension` folder.
4. Pin ADSBLCK from the puzzle-piece menu.

The extension isn't in the Chrome Web Store yet, so it doesn't update by itself. To update, replace the folder and press the reload arrow on its card.

## Known limits (please read)

- **Video ads inside the YouTube and Instagram apps** come from the same servers as the videos. No DNS-based blocker can remove them without breaking the video. In Chrome, the extension handles YouTube.
- **One VPN at a time:** Android allows only one, so starting another VPN turns ADSBLCK off.
- **Apps that skip the phone's DNS** (their own encrypted DNS, or fixed addresses) can get past any DNS blocker, including ADSBLCK and its trap. Per-app blocking works on lookups, so it's for apps you don't trust, not a hard lock.
- **Still on 0.9.0?** Please update to the latest beta: in 0.9.0 another app could switch protection off ([details](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.1-beta)).
- **Private DNS** set to a provider name sends lookups around ADSBLCK. The app warns you when this happens.
- **Strong blocklists** may break a site now and then. Tap **Allow** on the matching line in Activity.
- This is a **beta**. Expect rough edges, and please report them.

## Privacy

See [PRIVACY.md](PRIVACY.md). In short: everything runs on your device, nothing about your browsing is sent to us, and Problem reports record error types and counts, never site names.

## Help and common questions

**A site or app stopped working.** Open **Activity**, find a line from that moment and tap **Allow**. You can also add the site under **Protect › Your sites**, or skip the whole app under **Protect › Apps**.

**It says "Ads aren't being blocked".** Android's Private DNS is sending lookups around ADSBLCK. Open Android **Settings › Private DNS** and choose **Automatic** or **Off**.

**I still see ads in YouTube or Instagram.** Those apps serve ads from the same servers as the videos, so no DNS blocker can remove them. In Chrome, use the extension.

**My other VPN turned ADSBLCK off.** Android allows one VPN at a time. Turn ADSBLCK back on when you are done.

**Does it drain the battery?** Barely. It handles only site-name lookups, not your downloads, and it remembers answers.

**How do I update?** From 0.9.3 the app tells you when a new version is out: open **Settings › App updates**, tap **Update** and confirm when Android asks. The first time, Android also asks you to allow ADSBLCK to install its own updates. On 0.9.2 or older, download the new APK from Releases and open it once; it installs over the old one and keeps your settings.

**Why isn't ADSBLCK on Google Play?** Google Play rejects apps like this one when they interfere with ads in other apps, because apps on the store earn money from ads. To be listed, ADSBLCK would have to drop the features that make it powerful, like blocking ads in every app. So the Android app lives here on GitHub and, from 0.9.3, updates itself from here.

## Report a problem

[Open an issue](https://github.com/alimahy/ADSBLCK/issues/new/choose) and pick the form that fits: **Something isn't working**, **A site or app broke**, or **Idea**.
On Android, attach the report from **Settings › Problem reports › Share report**. It contains no site names.
**Please don't paste `adb logcat` output.** It can contain the sites you visited.
Security problems: please report them privately (see [SECURITY.md](SECURITY.md)).
What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Licence and credits

ADSBLCK is free to download and use during the beta. It is closed source: all rights reserved, no warranty.
It uses open-source blocklists and libraries. See [NOTICES.md](NOTICES.md).
