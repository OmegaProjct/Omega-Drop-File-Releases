# Changelog

## [0.1.2] - 2026-12-14

#### Hinzugefügt
- **Live-Upload-Telemetrie**: Desktop-App und Web-Bereich zeigen während großer Uploads übertragene Datenmenge, Geschwindigkeit (`MB/s`) und erwartete Restzeit an.
- **Discord-Medienvorschau für Freigabe-Links**: Ungeschützte Links mit Videos oder Bildern liefern automatisch passende Vorschaudaten für Discord und andere Messenger (ohne Passwort-Links preiszugeben).

#### Geändert
- **Hoher Kontrast & kräftigere Schrift in der Desktop-App**: Dunkle Karten mit deutlich höherem Schriftkontrast, dickeren Schriftgewichten und besser lesbaren Abständen.

## [0.1.1] - 2026-12-14

#### Behoben
- **Desktop-Anmeldung ohne Webseiten-Feld**: Das unnötige Server-Adressfeld auf dem Anmeldebildschirm wurde entfernt — die App verbindet sich direkt automatisch.
- **Stabile Desktop-Verbindung**: Anmeldung, Transfer-Historie und Link-Löschung laufen nun direkt über den nativen Verbindungsdienst statt über den Browser-Kontext und beheben damit den `Failed to fetch`-Fehler.

## [0.1.0] - 2026-12-14

#### Hinzugefügt
- **Windows Desktop-Widget**: Tray-Popup über dem Infobereich sowie abkoppelbares, frei verschiebbares Schwebefenster.
- **Große Datei- & Ordner-Transfers**: Fortsetzbare Uploads bis 10 GB inklusive Erhalt kompletter Ordnerstrukturen.
- **Laufzeit-Zahlenrad**: Stunden- und Minutenauswahl bis maximal 48 Stunden mit Schnellwahl-Tasten.
- **Dropbox-Explorer & Vorschau-Player**: Ordnernavigation direkt im Browser mit Video-, Audio-, Bild-, PDF- und Textvorschau sowie ZIP-Gesamtdownload.
- **Historie & Schutz**: Live-Status für „Angeschaut“ und „Heruntergeladen“, optionales Link-Passwort (4–30 Zeichen), Download-Limits, 12 Sprachen und separates Admin-Portal.
