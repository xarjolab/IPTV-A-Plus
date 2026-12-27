<p align="center"><img src="bilder/hero-de.png" alt="IPTV A+. Dein Fernsehen. Deine Quellen. Live TV, Filme und Serien aus deiner eigenen Quelle." width="100%"></p>

<p align="center"><a href="https://github.com/xarjolab/IPTV-A-Plus/releases/latest/download/IPTV-A-plus-macOS.dmg"><img src="bilder/laden-de.png" alt="Für Mac laden" width="210"></a></p>

<p align="center"><strong>Deutsch</strong> | <a href="README.en.md">English</a> &nbsp;·&nbsp; <a href="https://arjolab.ch/apps/iptv-a-plus/">arjolab.ch</a></p>

<p align="center">macOS 15 oder neuer · Apple Silicon &amp; Intel · signiert und von Apple notarisiert · Testversion 0.0.1</p>

Ein neutraler IPTV-Player für Quellen, die du selbst einträgst (Xtream Codes oder M3U). IPTV A+ liefert keine Sender, keine Playlists und keine eigenen Inhalte mit.

## Jetzt

Weiterschauen, laufende Sendungen, Favoriten und Neues auf einer ruhigen Startseite. Auf Wunsch auch Spiele deiner Teams und Sportarten.

<p align="center"><img src="bilder/tv-jetzt.png" alt="IPTV A+ auf Apple TV: Startseite Jetzt mit Weiterschauen und dem Film Das Tal" width="100%"></p>

## Live

Favoriten, eigene Ordner, Kategorien und Programmführer. Mit Multiview laufen mehrere Sender gleichzeitig nebeneinander.

<p align="center"><img src="bilder/tv-live.png" alt="IPTV A+ auf Apple TV: Live mit Favoriten, laufenden Sendungen und Kategorien" width="100%"></p>

## Filme und Serien

Posterreihen nach Kategorie, mit Detailansicht, Staffeln und Folgen. Dein Wiedergabestand bleibt erhalten.

<p align="center"><img src="bilder/tv-filme.png" alt="IPTV A+ auf Apple TV: Filme und Serien als Posterreihen" width="100%"></p>

## Unterwegs auf iPhone und iPad

Gleicher ruhiger Aufbau auf allen Apple-Geräten. Auf Wunsch gleicht dein privates iCloud-Konto Favoriten, Ordner, Einstellungen und den Wiedergabestand automatisch ab.

<p align="center"><img src="bilder/iphone-uebersicht.png" alt="IPTV A+ auf dem iPhone: Live, Jetzt und Filme & Serien nebeneinander" width="100%"></p>

## Privat gedacht

- Kein Konto bei ARJOLAB, kein eigener Server, keine Werbung, kein Tracking.
- Zugangsdaten und Kindersicherungs-PIN liegen im Schlüsselbund deines Geräts.
- Die App verbindet sich direkt mit der Quelle, die du selbst einträgst. Nach Möglichkeit HTTPS verwenden.
- Optionaler Abgleich über deine private iCloud-Datenbank. ARJOLAB hat keinen Zugriff darauf.
- Ausserhalb der Stores prüft die App höchstens einmal täglich bei GitHub auf eine neue Version (Updates per EdDSA-Signatur geprüft).

Mehr unter [Datenschutz](https://arjolab.ch/apps/iptv-a-plus/datenschutz/).

## Installieren

1. [IPTV-A-plus-macOS.dmg](https://github.com/xarjolab/IPTV-A-Plus/releases/latest/download/IPTV-A-plus-macOS.dmg) laden und öffnen.
2. Die App in den Ordner «Programme» ziehen (Dateiname technisch `Rryma TV.app`, im Finder und Dock angezeigt als **IPTV A+**).
3. IPTV A+ öffnen und deine eigene Xtream- oder M3U-Quelle eintragen.

Updates installierst du direkt in der App über das Menü «IPTV A+» → «Nach Updates suchen …».

| | |
|---|---|
| Mac | macOS 15 oder neuer, Universal (Apple Silicon & Intel) |
| Benötigt | eigene, rechtmässig nutzbare Xtream- oder M3U-Quelle |
| Sprachen | Deutsch und Englisch |
| iPhone, iPad, Apple TV | hier noch kein öffentlicher Download |
| Google TV | hier noch kein öffentlicher Download |

<details>
<summary><strong>Download prüfen</strong></summary>

Die Prüfsumme muss mit der Datei <code>.sha256</code> beim [Release](https://github.com/xarjolab/IPTV-A-Plus/releases/latest) übereinstimmen:

```bash
shasum -a 256 ~/Downloads/IPTV-A-plus-macOS.dmg
```

Nach der Installation prüft macOS Signatur und Notarisierung:

```bash
spctl -a -vv "/Applications/Rryma TV.app"
```

</details>

## Gut zu wissen

IPTV A+ `0.0.1` (Build 13) ist eine öffentliche Testversion und ersetzt das frühere ArjoIPTV. Dieses Repository enthält keinen App-Quellcode und keine Playlists, nur Informationen, Lizenzhinweise und die fertige Mac-App. Alle Screenshots zeigen erfundene Beispieldaten.

[Änderungen](CHANGELOG.md) · [Hilfe](SUPPORT.md) · [Sicherheit](SECURITY.md) · [Drittkomponenten & Lizenzen](LIZENZEN.md)

---

<p align="center">© 2026 <a href="https://arjolab.ch">ARJOLAB</a>. Alle Rechte vorbehalten, siehe <a href="LICENSE">LICENSE</a>.</p>
