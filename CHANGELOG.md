# Changelog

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
