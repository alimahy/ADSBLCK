# ADSBLCK privacy (beta)

**Short version:** ADSBLCK runs on your device. Nothing about your browsing is sent to us.

## Android app

- **What it looks at:** only the *names* of sites that apps ask for (for example `ads.example.com`). It never sees page content, passwords, messages or downloads.
  Browser filtering is a test feature and off by default. With it on, browser connections are handled on the phone itself and nothing is sent anywhere. It does not filter or store page content.
- **Where lookups go:** names that aren't blocked are sent to the DNS service you choose in Settings: AdGuard (unfiltered), Cloudflare or Google. They are encrypted (DoH) unless the network blocks that.
- **Blocklists** are downloaded straight from each project's own site (GitHub, jsDelivr, oisd.nl and others). Those sites see a normal download request.
- **App updates** (Settings, on by default, can be turned off): once a day the app asks GitHub for ADSBLCK's public release list, and downloads a new version from GitHub when you tap **Update**. GitHub sees a normal download request with your IP address. Nothing about your phone or your browsing is sent.
- **Network check** (Home › Your network): ADSBLCK reads what Android reports about the current network (Wi-Fi or mobile data, whether the internet works, battery and data saving). It never reads the Wi-Fi name. To test what works, it looks up the fixed name `example.com` at the DNS server you chose and at its backup; nothing about your browsing is in that test. The test runs when you open Home, and by itself each time the network changes while protection is on.
- **Fastest DNS** (Settings › DNS resolver): to time them, the app looks up the fixed test names `example.com`, `example.org` and `example.net` at AdGuard, Cloudflare and Google. Nothing about your browsing is in that test. It runs when you tap **Find**, and, while **Pick the fastest automatically** is on (the default from 0.9.4), once on each network the phone joins with protection on. With that setting on, the app may switch between the three by itself, so any of them may answer your lookups. Turn the setting off, or choose a service by hand, to keep one.
- **Stored on the phone only:** counts of blocked ads and trackers, and the recent blocked list shown in Activity, with the app that asked. These never leave the phone.
- **Problem reports** (Settings) record error types and counts, and network changes by type (Wi-Fi, mobile data, none), never site names, network names or addresses. Nothing is sent unless you tap **Share report**, and then only to the place you choose.
- **Account server row:** tapping it searches *your own Wi-Fi* for an ADSBLCK account server. It runs only when you tap it, stays on your local network, and isn't needed for blocking.
- **Encrypted only** (Settings, off by default): lookups are never sent unencrypted. On a network that blocks encryption, sites won't load until it works again.
- **Your installed apps:** ADSBLCK reads the list of installed apps (Android's "query all packages" permission) only to show which app asked for each site and to let you block or skip an app. The list stays on the phone.
- **Notifications** about dangerous sites are shown on your phone only.

## Chrome extension

- Blocking runs inside Chrome using its built-in blocking rules.
- **The Health log** keeps platform names, which layer missed, rule version, counts and code names (like JSON field names). It never keeps URLs, page titles, video IDs, post text or user names.
- **Rule updates and repair reports are switched off** in this beta. The extension makes no connection to any ADSBLCK server.

## Contact

Questions: open an issue at https://github.com/alimahy/ADSBLCK/issues
