# Changelog

## 0.9.4 beta (Android): 7 December 2026

[Download](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.4-beta)

**Android**
- **New: picks the fastest DNS by itself** (Settings › DNS resolver › "Pick the fastest automatically", on by default). Once on each network the phone joins while protection is on, ADSBLCK times AdGuard, Cloudflare and Google and switches when another one is clearly faster there (at least 40 ms and half again faster), or when yours doesn't answer. This means your lookups may go to any of the three companies. Choosing a service by hand turns it off, and so does the switch.
- **New: welcome guide.** A new install opens with six short steps: what ADSBLCK does, how it works, turning it on, the permissions it asks for (notifications, running in the background, and installing apps, which is used **only to update ADSBLCK**), what it does by itself, and a request for a coffee. Help has a button to show it again.
- **Changed:** problem reports now say whether the automatic pick is on and log each switch (service and network type only).

## 0.9.3 beta (Android): 7 December 2026

[Download](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.3-beta)

**Android**
- **New: the app updates itself from GitHub** (Settings › App updates). Once a day it asks GitHub whether a newer version is out and tells you. Nothing installs until you tap **Update**. Before installing, it checks that the download matches the file on GitHub and is signed with the same key as your app. You can turn the daily check off.
- **New: "Your network" on Home.** Shows which network the phone is on, whether the internet works on it, and which features work there (ad blocking, encrypted lookups, dangerous-site protection). When sites stop loading it says why: the network dropped, it needs a sign-in, Android's battery or data saving is holding ADSBLCK back, or the DNS servers aren't answering. It also points out when encrypted lookups are switched off, with a one-tap fix.
- **New: automatic network check.** Each time the phone joins a network (also from one Wi-Fi to another) while protection is on, ADSBLCK tests what works there. You get a notification only when the new network has a problem you can't see: it needs a sign-in, it blocks encrypted lookups, its DNS doesn't answer, or Android is holding ADSBLCK back. Switch it off under Android's notification settings ("Network problems").
- **New: Find the fastest DNS** (Settings › DNS resolver). Times AdGuard, Cloudflare and Google on the network you're on, encrypted and normal, and offers the quickest. It only runs when you tap it and never switches by itself.
- **Better problem reports:** they now record network changes (by type only, never the network's name) and the system's error codes, so a report can tell a Wi-Fi drop from a server problem.
- **New: "Buy me a coffee"** at the top of the Help page: a link to tip the developer with InstaPay (Egyptian bank accounts). ADSBLCK stays free, with no ads and no account.
- **New permission:** "install unknown apps", used only for ADSBLCK's own updates. Android asks you to allow it the first time you update.
- **Added:** why ADSBLCK isn't on Google Play (Help).

## 0.9.2 beta (Android) · 0.1.1 beta (Chrome): 7 December 2026

[Download](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.2-beta)

**Android**
- **New: Encrypted only** (Settings, off by default). Lookups are never sent unencrypted; on networks that block encryption, sites wait instead.

**Chrome**
- **Fixed:** a sponsored post whose "Sponsored" or "Promoted" label appeared a moment after the post could be missed. Posts are now re-checked for 10 seconds.
- **Changed:** the popup says "No problems seen" instead of "Working fully", because a quiet log can't prove that no ad got through.

## 0.9.1 beta (Android): 7 December 2026

Security update. [Download](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.1-beta)

- **Fixed:** other apps could switch protection off by sending the widget's on/off message. The widget now uses a private receiver.
- **Changed:** the browser filter no longer opens normal browser pages (it only shows the red warning page for dangerous sites).
- **Fixed:** blocklist downloads are capped at 64 MB, and the old list stays in use until the new one has fully arrived.
- **Fixed:** the home screen date now changes at midnight while the app stays open.

## 0.9.0 beta (Android) · 0.1.0 beta (Chrome): 7 December 2026

First public beta. [Download](https://github.com/alimahy/ADSBLCK/releases/tag/v0.9.0-beta)

**Android**
- Ad, tracker and scam blocking for every app, with built-in, Light and Strong lists
- Fake-address check with plain-words reasons, **Allow**, and a red warning page with **Go to the real site**
- Decoy trap: a self-test at every start, plus **Test the trap**
- Encrypted DNS, your choice of three DNS services, with automatic fallback
- Per-app activity, per-app blocking of lookups (Wi-Fi / mobile data) and a hold for new apps
- Browser filtering (test feature, off by default)
- Quick Settings tile, widget and private Problem reports

**Chrome**
- Ad and tracker blocking (about 43,000 domains), YouTube ad removal with a backup skip layer
- Social sponsored-post hiding (beta, not yet tested on the live sites), tracking-ping blocking, opt-in clean links

**Fixed while testing the beta**
- The tunnel now runs on the real Wi-Fi or mobile network, not on itself
- A failed first list download now retries within minutes
- ADSBLCK now turns itself off cleanly, with a notice, if it keeps failing, so you never lose the internet
- A slow DNS server: the backup is asked after 0.3 s, and waiting lookups no longer pile up
