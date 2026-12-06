<p align="center"><img src="docs/media/banner.png" width="100%" alt="ADSBLCK beta: ad, tracker and scam blocking for Android and Chrome. Android v0.9.0 beta, Chrome v0.1.0 beta, no root, free"></p>

# ADSBLCK (beta)

**Free ad, tracker and scam blocking for Android (no root) and Chrome.**
This is a public beta: free to download and use. The source code is not published.

| | Download | Status |
|---|---|---|
| Android app | [ADSBLCK-0.9.0-beta.apk](https://github.com/alimahy/ADSBLCK/releases/download/v0.9.0-beta/ADSBLCK-0.9.0-beta.apk) | Beta, Android 8.0 and newer |
| Chrome extension | [ADSBLCK-extension-0.1.0-beta.zip](https://github.com/alimahy/ADSBLCK/releases/download/v0.9.0-beta/ADSBLCK-extension-0.1.0-beta.zip) | Beta, Chrome 120 and newer (Edge and Brave also work) |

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

## Why ADSBLCK exists: the gap in today's blockers

Ad blockers for Android that don't need root work in one of three ways. Each has a weak spot:

| Kind | Weak spot |
|---|---|
| **DNS blockers** (look at site names only) | Light and fast. But a blocked site is just a silent "no". You rarely learn *why* something was blocked, or that a link was a fake copy of your bank |
| **Full firewalls** (send all your traffic through the phone's VPN) | Powerful, but every byte goes through the app. That costs battery, and on some phones it can make the connection hang |
| **Traffic openers** (read encrypted web traffic) | Remove more ads, but they need a certificate and ask you to trust them with your encrypted traffic |

ADSBLCK stays in the light first group, so it handles only site-name lookups and costs almost no battery. It adds what that group usually lacks:

- **It tells you why.** Every dangerous site it stops comes with a notification in plain words: *"Fake PayPal address: the address starts with paypal.com, but it really belongs to secure-login.xyz."* You also get **Allow** if you trust it.
- **It spots fake addresses itself, not only known ones from lists.** Fake brand prefixes (`paypal.com.secure-login.xyz`), a brand name plus a bait word (`paypal-account-verify.com`), swapped look-alike characters (`paypa1-login.com`, `rn` for `m`) and letters from other alphabets are caught by an address check on the phone, even before any list knows the site.
- **It knows which app asked.** It shows which app asked for each blocked site, and the firewall works per app on Wi-Fi or mobile data. It does this inside the DNS path, so it costs no extra battery.
- **The decoy trap** (below): ADSBLCK checks its own protection.
- **It is private by design.** Lookups are encrypted (DoH). Problem reports never record site names. Nothing about your browsing is sent to us.

## The decoy trap

Most blockers check a site once, at the door. If a bug, a cached answer or a second way out skips that check, nobody notices.

ADSBLCK has **one check at the door and a second check at every way out**:

1. **The last line.** Every exit from the phone asks the trap before anything leaves: the DNS server, the encrypted DNS route, the browser filter and even answers saved in the cache. A site already known to be dangerous is stopped on the spot. If the trap ever fires, something got past the first check, so you are warned right away.
2. **A decoy proves the trap works.** Each time protection starts, ADSBLCK makes a new random decoy name (like `trap-3f9c1a2b7d4e.invalid`) and pushes it through the exit on purpose. The decoy must be stopped *without opening any network connection*. If it isn't, Problem reports show *"Trap self-test FAILED"*. You can also run this yourself with **Test the trap**.
3. **Answers saved earlier can't slip out.** If a site is marked dangerous after its address was already saved in the cache, the old answer is still stopped.

**Why this is powerful:** protection that tests itself. Every time ADSBLCK starts, the decoy *proves* the dangerous-site block holds on every way out. You don't have to hope it does. A gap between the first check and an exit, the kind of bug that would otherwise go unseen, gets found and reported. The decoy name is random and changes every run, so nothing outside the phone can know it in advance.

**What it is not:** the trap doesn't find *new* dangerous sites by itself. That's the job of the lists and the address check. The trap makes sure that once something is marked dangerous, *no path* lets it through. It also can't see apps that skip ADSBLCK entirely (see Known limits).

**Is it unique?** We searched and haven't found another phone ad blocker that does this. Some DNS services offer test addresses that *you* can look up to check filtering. As far as we know, none tests every way out automatically with a random decoy at each start. If you know one that does, please open an issue and we'll correct this.

## What the Android app does

- **Blocks ads and trackers** in all apps, using open-source blocklists you choose: built-in (works offline), Light or Strong. The lists update weekly.
- **Dangerous sites:** phishing, scam and malware lists, plus the on-phone fake-address check. You get a notification with the reason, or a red warning page in browsers with **Go to the real site** (the real address comes from ADSBLCK's own list, never from the suspicious site).
- **Decoy trap** with a self-test at every start and a **Test the trap** button.
- **Encrypted DNS (DoH)** to your choice of three well-known DNS services. It switches to plain DNS by itself if a network blocks encryption.
- **Stays fast when a DNS server is slow:** answers are cached, and a backup server from another company is asked if the main one doesn't answer within 0.3 seconds.
- **Per-app control:** see which app tried to load the most trackers. Block an app's internet on Wi-Fi, mobile data or both. Hold new apps until you allow them. Skip apps that misbehave.
- **Your own rules:** always allow or always block a site, including its sub-sites.
- **Browser filtering** (test feature, off by default): removes ads served from the page's own address, in browsers only. It needs a certificate that ADSBLCK makes on your phone. Banking and other apps are never touched.
- **Keeps itself running:** starts again after a restart if it was on. It repairs the tunnel if it stops, and turns itself off cleanly (with a notice) rather than leave you without internet.
- **Quick Settings tile, home screen widget, and Problem reports** that never record which sites you visit.

**No root needed.** ADSBLCK uses Android's VPN feature only to see site-name lookups on your phone. Your traffic doesn't go to a remote server, and your location and speed don't change.

## What the Chrome extension does

- **Blocks ad and tracker sites** using Chrome's built-in blocking (about 43,000 domains).
- **YouTube:** removes ad data from the player before it plays. A backup layer mutes and skips any ad that still starts, and the anti-adblock popup is removed.
  *Beta:* tested against YouTube's own data, but skipping a live ad hasn't been observed yet.
- **Social sites (Beta, not yet tested on the live sites):** hides sponsored posts on Facebook, Instagram, X, Reddit and LinkedIn.
- **Privacy:** blocks tracking pings to other sites. **Clean links** (opt-in) removes ad click IDs such as `gclid` and `fbclid` from links.
- **Self-check:** when an ad gets past, it records *which part* missed (code names only, never pages or videos), so the rules can be fixed.

## Install

### Android
1. Download `ADSBLCK-0.9.0-beta.apk` from [Releases](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.0-beta).
2. Open it. Android will ask to allow installs from your browser or file manager. Allow it for this install.
   Play Protect may say the app is unknown, because it isn't on Google Play. Choose **Install anyway**.
3. Open ADSBLCK, tap the switch and accept the VPN request.
4. If it says *"Ads aren't being blocked"*: go to Android **Settings › Private DNS** and set it to **Automatic** or **Off**.

Check the file you downloaded. Its SHA-256 is listed on the release page, and the signing certificate is:
`SHA-256 0a:1f:94:d0:da:18:52:7c:26:a6:7f:40:bd:48:43:a0:ba:6f:36:8c:f1:a5:4f:1c:da:58:bf:38:1d:3a:a3:b5`

### Chrome, Edge, Brave
1. Download `ADSBLCK-extension-0.1.0-beta.zip` and unzip it somewhere it will stay.
2. Open `chrome://extensions` (Edge: `edge://extensions`, Brave: `brave://extensions`).
3. Turn on **Developer mode** and click **Load unpacked**. Pick the `ADSBLCK-extension` folder.
4. Pin ADSBLCK from the puzzle-piece menu.

The extension isn't in the Chrome Web Store yet, so it doesn't update by itself. To update, replace the folder and press the reload arrow on its card.

## Known limits (please read)

- **Video ads inside the YouTube and Instagram apps** come from the same servers as the videos. No DNS-based blocker can remove them without breaking the video. In Chrome, the extension handles YouTube.
- **One VPN at a time:** Android allows only one, so starting another VPN turns ADSBLCK off.
- **Apps that skip the phone's DNS** (their own encrypted DNS, or fixed addresses) can get past any DNS blocker, including ADSBLCK and its trap. The per-app firewall is for apps you don't trust, not a hard lock.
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

**How do I update?** Download the new APK from Releases and open it. It installs over the old one and keeps your settings. Watch this repo (**Watch › Custom › Releases**) to hear about new versions.

## Report a problem

[Open an issue](https://github.com/alimahy/ADSBLCK/issues/new/choose) and pick the form that fits: **Something isn't working**, **A site or app broke**, or **Idea**.
On Android, attach the report from **Settings › Problem reports › Share report**. It contains no site names.
**Please don't paste `adb logcat` output.** It can contain the sites you visited.
Security problems: please report them privately (see [SECURITY.md](SECURITY.md)).
What changed in each version: [CHANGELOG.md](CHANGELOG.md).

## Licence and credits

ADSBLCK is free to download and use during the beta. It is closed source: all rights reserved, no warranty.
It uses open-source blocklists and libraries. See [NOTICES.md](NOTICES.md).
