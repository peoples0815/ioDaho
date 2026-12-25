# GeoCheck – Android
**Version 2.0.2 · für ioBroker-Adapter GeoCheck 0.1.x · GEOCHECK2 (für Profilbilder mindestens 0.1.7)**

GeoCheck informiert dein Smart Home darüber, ob du zu Hause, in der Nähe, auf dem Heimweg oder abwesend bist. GPS und ausgewählte Heim-WLANs werden lokal ausgewertet. Bei unklarer Lage wird UNKNOWN gemeldet. Telegram überträgt verschlüsselte Statusmeldungen an den ioBroker-Adapter. Es ist keine öffentliche Erreichbarkeit von ioBroker erforderlich.

> Nur für Komfortautomationen, nicht für Alarmanlagen, Zutrittskontrolle, Personenschutz oder Sicherheitssteuerungen.

## Voraussetzungen
- Android 8 (API 26) oder neuer mit Google Play-Diensten.
- Persönliches Telegram-Konto, Internetzugang, Standortberechtigung.
- Eingerichteter [ioBroker-Adapter GeoCheck](https://github.com/peoples0815/ioBroker.geocheck), Version 0.1.x.
- Persönlicher, noch gültiger QR-Code vom Administrator. Die V1-App und das alte JavaScript-Protokoll sind nicht kompatibel.

## Einrichtung
1. GeoCheck 2 installieren, Intro und Sicherheitshinweis bestätigen.
2. Im Adapter unter **Bewohner** eine Einladung für den eigenen Namen erstellen lassen und den QR-Code scannen. Er enthält Botname, API-ID und API-Hash, Heimatzone, WLAN und persönlichen Schlüssel. Keine manuelle Eingabe dieser Telegram-API-Daten nötig.
3. Profilbild (Alex, Robin oder eigenes Foto) auswählen. Das ausgewählte kleine Profilbild wird nach Einrichtung automatisch verschlüsselt an ioBroker übertragen. Kontodaten prüfen und **Mit Telegram verbinden** anklicken.
4. Eigene Telefonnummer eingeben, Telegram-Code anfordern; im offiziellen Telegram-Client ablesen und in GeoCheck bestätigen. Telegram-Passwort nur eingeben, wenn Telegram es anfordert.
5. Heimatposition, Radien, Netzwerk und erforderliche Berechtigungen bestätigen. Für Hintergrundbetrieb Akkuoptimierung möglichst deaktivieren.
6. Verbindungstest starten. Die App zeigt während des Tests an, wo der Administrator freigeben muss: ioBroker → Instanzen → GeoCheck → Bewohner → Freigeben. Ab Adapter 0.1.5 wird die Anfrage live am Bewohner angezeigt. Nach verschlüsselter Empfangsbestätigung wartet die App bis zu fünf Minuten ab Testbeginn auf die manuelle Freigabe. Danach bei Bedarf erneut testen. Erst nach gültiger verschlüsselter Antwort kann die Überwachung gestartet werden.
7. **Überwachung starten**. Status, Diagnose und optionale einzelne Benachrichtigungen befinden sich in der App. Den App-Zugriff kann man über App-Sicherheit mit Geräteauthentifizierung schützen.

Bei einer neuen Einladung nach Schlüsselwechsel: Überwachung stoppen, Telegram abmelden, über das Drei-Punkte-Menü die neue QR-Konfiguration importieren. Für andere Bewohner erzeugt ausschließlich der Administrator separate Einladungen im Adapter. Das Menü „Weitere Bewohner“ erklärt dies.

## Profilbild und Anwesenheitsverlauf

Die App synchronisiert das von dir ausgewählte Profilbild automatisch mit dem GeoCheck-Adapter V0.1.7 oder neuer, sobald dein Bewohner freigegeben ist. Es wird kein Originalfoto übertragen, sondern ein kleines neu erzeugtes JPEG ohne GPS-/EXIF-Metadaten. Das Bild erscheint im ioBroker-Bewohnereintrag und auf entsprechend konfigurierten VIS-Karten. Bei Änderung des Bildes wird es erneut synchronisiert. Ohne erfolgreiche Rückmeldung wird erst später erneut versucht. Im Menü Diagnose steht, ob ioBroker das Profilbild bestätigt hat.

Der Adapter erfasst die Statuswechsel für 48 Stunden. Frühere, nicht aufgezeichnete Daten werden nicht ergänzt. Die Historie liegt auf deinem ioBroker, nicht als zusätzlicher Verlauf in der App. Die GeoCheck-Bewohnerkarte für VIS-1 und VIS-2 ist Bestandteil des Adapters.

## Status und Datenschutz
WLAN ist eine zusätzliche positive Anwesenheitsquelle, keine Voraussetzung für HOME. GPS kann auch ohne Heim-WLAN einen Status bestimmen. Bei widersprüchlichen Quellen oder veralteten Messungen ist UNKNOWN möglich. Laufende Nachrichten enthalten keine GPS-Koordinaten. Telegram transportiert Status, Personenkennung, Messzeit und Quelle verschlüsselt mit AES-256-GCM. Telegram-Kontometadaten bleiben für Telegram sichtbar. Persönliche QR-Codes niemals öffentlich teilen.

## Versionen
| App | ioBroker | Änderungen |
|---|---|---|
| 2.0.2 | GeoCheck-Adapter 0.1.x (0.1.7 für Bildübertragung, Historie und VIS) | Automatische verschlüsselte Profilbild-Synchronisierung, Diagnose für ioBroker-Bestätigung |
| 2.0.1 | GeoCheck-Adapter 0.1.x (0.1.5 für Live-Freigabe) | Eindeutige manuelle Freigabeanleitung, Empfangsbestätigung und fünfminütige Wartephase |
| 2.0.0 | GeoCheck-Adapter 0.1.x | Individuelles QR-Pairing, automatische Schlüsselübernahme, Adapter-Freigabe, GEOCHECK2 |
| 1.5.1 | JavaScript 1.2.1 / GEOCHECK1 | Vorherige Generation mit JavaScript, manueller Registrierung und gemeinsamem Code |

Version 2 ist für den ersten Test als separate Android-App (GeoCheck 2) installierbar. Vor dem Test die alte Überwachung stoppen. Es handelt sich um eine Testversion. Entwickler: peoples0815. Lizenz für die öffentliche Nutzung noch nicht festgelegt.
