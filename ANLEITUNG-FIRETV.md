# FLOH IPTV auf Fire TV und Android TV installieren

*[English](INSTALL-FIRETV.md) · Deutsch*

FLOH IPTV ist ein Player für IPTV-Playlists (M3U) mit Programmführer. Die App
bringt keine Sender mit: Du trägst den Playlist-Link deines eigenen Anbieters ein.

![Startseite](bilder/firetv-startseite.png)

## Fire TV (Stick, Cube)

1. **Downloader** installieren: auf der Startseite **Suchen**, „Downloader“ eingeben und die App
   von *AFTVnews* installieren.
2. Installation erlauben: **Einstellungen → Mein Fire TV → Entwickleroptionen → Apps unbekannter Herkunft**
   bzw. **Unbekannte Apps installieren** und dort **Downloader** einschalten.
   Fehlen die Entwickleroptionen: **Einstellungen → Mein Fire TV → Info** öffnen und
   sieben Mal auf den Gerätenamen klicken.
3. Downloader öffnen und diesen Link eingeben:
   `kingflooow.github.io/floh-iptv/apk`
   (oder ausführlich: `https://github.com/kingflooow/floh-iptv/releases/latest/download/FLOH-IPTV.apk`)
4. **Installieren**, danach **Öffnen**. FLOH IPTV steht danach unter *Apps*.

## Android TV / Google TV

Wie beim Fire TV mit der App **Downloader** aus dem Play Store. Dort erlaubst du beim ersten Mal
die Installation unbekannter Apps für Downloader, wenn das Gerät danach fragt.

## Playlist eintragen

Am einfachsten mit dem Handy:

1. FLOH IPTV öffnen und **OK** drücken, dann auf *Playlist am Handy eingeben* noch einmal **OK**.
2. Den QR-Code auf dem Fernseher mit dem Handy scannen (oder die Adresse daneben im Browser
   öffnen). Das Handy muss im selben WLAN sein.
3. Den Playlist-Link deines Anbieters oder deinen Xtream-Codes-Login einfügen und absenden: die
   Senderliste lädt.

Ohne Handy: in den Einstellungen auf *Playlist-Link* (oder *Xtream-Codes-Login*) **OK** drücken,
mit der Bildschirmtastatur eintippen, mit **⏯ (Weiter)** bestätigen und **Zurück** drücken.

Das Programm (EPG) holt sich die App aus der Playlist, sonst kannst du den Link in den
Einstellungen unter *Link zum TV-Programm* eintragen.

## Bedienung mit der Fire-TV-Fernbedienung

| Taste | Wirkung |
|---|---|
| OK (Mitte) | Senderliste öffnen, Sender abspielen |
| Hoch / Runter | nächster / vorheriger Sender |
| ⏩ / ⏪ | Sender weiter / zurück, in der Liste eine Seite |
| ⏯ | Infoleiste, noch einmal: Optionen (Tonspur, Favorit); in der Senderliste: Optionen (Favorit, Sender oder Gruppe ausblenden) |
| ☰ (Menü) | Einstellungen |
| Zurück | Infoleiste weg, dann Startseite; auf der Startseite zweimal: beenden |

Bei einem Film: Links / Rechts springen (gedrückt halten für größere Sprünge), ⏩ / ⏪ fünf Minuten,
OK oder ⏯ Pause, Hoch Optionen (Tonspur, von vorn), Runter Liste. Beim nächsten Mal geht der Film
dort weiter, wo du aufgehört hast.

Fernbedienungen mit Farb- und Kanaltasten (viele Android-TV-Geräte) funktionieren wie am
Samsung-Fernseher: GELB Favorit (in der Senderliste: Optionen), GRÜN Favoriten, BLAU Einstellungen, CH+/CH- Sender.

![Vollbild mit Infoleiste](bilder/firetv-vollbild.png)

## Updates

Ab Version 1.8.0 sucht die App selbst nach einer neuen Version, lädt sie und fragt, ob sie
installiert werden soll. Wähle *Jetzt installieren*, bestätige im Fenster von Android und öffne
die App danach wieder. Einstellungen und Favoriten bleiben erhalten. Beim ersten Mal will das
Gerät vielleicht noch deine Erlaubnis: Schalte *Unbekannte Apps installieren* für FLOH IPTV ein,
wie schon für Downloader.

Unter *Einstellungen → Nach neuen Versionen suchen* schaltest du das ab. Die neue APK mit
Downloader zu installieren geht weiterhin; von einer Version vor 1.8.0 aus ist es der einzige Weg.
