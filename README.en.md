<p align="center"><img src="bilder/hero-en.png" alt="IPTV A+. Your TV. Your sources. Live TV, movies and series from your own source." width="100%"></p>

<p align="center"><a href="https://github.com/xarjolab/IPTV-A-Plus/releases/latest/download/IPTV-A-plus-macOS.dmg"><img src="bilder/laden-en.png" alt="Download for Mac" width="210"></a></p>

<p align="center"><a href="README.md">Deutsch</a> | <strong>English</strong> &nbsp;·&nbsp; <a href="https://arjolab.ch/apps/iptv-a-plus/">arjolab.ch</a></p>

<p align="center">macOS 15 or later · Apple silicon &amp; Intel · signed and notarized by Apple · test version 0.0.1</p>

A neutral IPTV player for sources you enter yourself (Xtream Codes or M3U). IPTV A+ does not include channels, playlists or any content of its own.

## Now

Continue watching, live programs, favorites and recent additions on one calm start screen. Optionally also shows games for your teams and sports.

<p align="center"><img src="bilder/tv-jetzt.png" alt="IPTV A+ on Apple TV: Now screen with Continue Watching and sample movie Das Tal" width="100%"></p>

## Live

Favorites, custom folders, categories and a TV guide. Watch multiple channels side by side with Multiview.

<p align="center"><img src="bilder/tv-live.png" alt="IPTV A+ on Apple TV: Live with favorites, airing shows and categories" width="100%"></p>

## Movies and series

Poster rows by category, with detail views, seasons and episodes. Your playback progress stays saved.

<p align="center"><img src="bilder/tv-filme.png" alt="IPTV A+ on Apple TV: Movies and series as poster rows" width="100%"></p>

## On iPhone and iPad

The same calm layout across Apple devices. Optionally sync favorites, folders, settings and playback progress through your private iCloud database.

<p align="center"><img src="bilder/iphone-uebersicht.png" alt="IPTV A+ on iPhone: Live, Now and Movies & Series side by side" width="100%"></p>

## Built for privacy

- No ARJOLAB account, no ARJOLAB server, no ads, no tracking.
- Credentials and parental PIN are stored in your device keychain.
- The app connects directly to the source you enter. Use HTTPS whenever your provider supports it.
- Optional sync via your private iCloud database. ARJOLAB has no access to it.
- Outside the stores, the app checks GitHub at most once a day for a newer version (updates verified via EdDSA signature).

More details in the [privacy policy](https://arjolab.ch/apps/iptv-a-plus/datenschutz/) (German).

## Install

1. Download [IPTV-A-plus-macOS.dmg](https://github.com/xarjolab/IPTV-A-Plus/releases/latest/download/IPTV-A-plus-macOS.dmg) and open it.
2. Drag the app into your Applications folder (bundle filename stays `Rryma TV.app` for upgrade compatibility; Finder and Dock display **IPTV A+**).
3. Open IPTV A+ and enter your own Xtream or M3U source.

Updates install directly inside the app via the IPTV A+ menu → "Check for Updates…".

| | |
|---|---|
| Mac | macOS 15 or later, Universal (Apple silicon & Intel) |
| Required | your own lawful Xtream or M3U source |
| Languages | German and English |
| iPhone, iPad, Apple TV | no public download here yet |
| Google TV | no public download here yet |

<details>
<summary><strong>Verify your download</strong></summary>

The checksum must match the <code>.sha256</code> file of the [release](https://github.com/xarjolab/IPTV-A-Plus/releases/latest):

```bash
shasum -a 256 ~/Downloads/IPTV-A-plus-macOS.dmg
```

After installing, let macOS verify signature and notarization:

```bash
spctl -a -vv "/Applications/Rryma TV.app"
```

</details>

## Good to know

IPTV A+ `0.0.1` (build 13) is a public test release replacing the earlier ArjoIPTV. This repository holds no app source code and no playlists, only information, license notices and the finished Mac app. All screenshots show fictional sample data in German.

[Changelog](CHANGELOG.md) (German) · [Support](SUPPORT.md) · [Security](SECURITY.md) · [Third-party licenses](LIZENZEN.md)

---

<p align="center">© 2026 <a href="https://arjolab.ch">ARJOLAB</a>. All rights reserved, see <a href="LICENSE">LICENSE</a> (German).</p>
