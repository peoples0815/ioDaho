# GeoCheck

**Dein Standort. Dein Smart Home.** · Android V3.0.0 · Entwickler: peoples0815

> [!WARNING]
> **Nur für Komfortautomationen!** GeoCheck ist nicht für Alarmanlagen, Zutrittssteuerung, Personenschutz oder andere sicherheitskritische Zwecke geeignet. Standort, Netzverbindung und Android-Hintergrundbetrieb können ausfallen. UNKNOWN ist weder ein Beweis für Anwesenheit noch für Abwesenheit.

## Was ist GeoCheck?

GeoCheck ermittelt auf dem Smartphone, ob sich ein Bewohner zu Hause, in der Nähe, auf dem Heimweg oder außerhalb der konfigurierten Zonen befindet. GPS und optional Heim-WLAN werden lokal ausgewertet. Für die Anwesenheit werden nur Status, Zeit und Erkennungsquelle verschlüsselt an ioBroker übertragen – keine laufenden GPS-Koordinaten. Ein kleines Profilbild wird ebenfalls verschlüsselt synchronisiert.

Ab V3.0.0 läuft der Versand über die Telegram Bot API. Jedes Smartphone hat einen eigenen Sendebot; der Haushalt hat einen Empfangsbot. Der Empfangsbot wird ausschließlich vom GeoCheck-Adapter abgefragt. Für die App wird **kein persönliches Telegram-Konto**, keine Telegram-App auf dem Smartphone und kein Telegram-Anmeldecode benötigt. Der Administrator benötigt für die Bot-Erstellung ein nach den Telegram-Regeln zulässiges Konto. Kein MQTT, kein öffentlicher ioBroker-Port, kein zusätzlicher Telegram-Adapter.

## Voraussetzungen

- Android 8 oder neuer (mit Google Play-Diensten für die Standortermittlung).
- Internetzugang auf Smartphone und ioBroker, Standortberechtigung, bei Heim-WLAN genaue Standortfreigabe und gegebenenfalls Berechtigung für Geräte in der Nähe.
- ioBroker mit aktuellem Admin (mind. 7.8.20), js-controller ab 5, Node.js ab 20 und **GeoCheck-Adapter V0.2.x**.
- Ein eigener Telegram-Empfangsbot, dessen Token nur im Adapter gespeichert wird. Nicht gleichzeitig mit einem anderen Adapter oder Webhook verwenden.
- Bewohner müssen über die Standortauswertung und den Zweck informiert sein.

## 1. Empfangsbot einmalig einrichten

1. Im Telegram-Konto des Administrators [@BotFather](https://t.me/BotFather) öffnen und `/newbot` eingeben.
2. Anzeigename und freien Benutzernamen vergeben, der auf `bot` endet. Bestehende GeoCheck-Empfangsbots können weiterverwendet werden.
3. Bot-Token kopieren und ausschließlich in ioBroker eintragen. Niemals in GitHub, Nachrichten oder Screenshots veröffentlichen.
4. GeoCheck-Adapter installieren bzw. aktualisieren, unter **Instanzen → geocheck.0 → Einstellungen** den Token eintragen. Optional die numerische Telegram-ID des Administrators hinterlegen.
5. Heimatposition in den allgemeinen ioBroker-Systemeinstellungen hinterlegen. Entfernungsradien und optional Heim-WLAN-SSIDs im Adapter konfigurieren.
6. Speichern und Adapter starten. **Gespeicherte Einstellungen testen** wählen. Der Adapter aktiviert Bot-zu-Bot-Kommunikation und Bot-Verwaltung über die offizielle Bot API.

Die verwendeten Telegram-Funktionen sind unter [Telegram-Bots](https://core.telegram.org/bots/features) und [Bot API](https://core.telegram.org/bots/api) dokumentiert. Die neue Kommunikation muss zunächst mit einem Testbewohner in der eigenen Installation geprüft werden.

## 2. Bewohner und Sendebot anlegen

1. Im Adapter den Tab **Bewohner** öffnen, **Bewohner hinzufügen** anklicken. Für einen bestehenden Bewohner stattdessen **Neu registrieren** verwenden.
2. Den vorbereiteten Link **Sendebot erstellen** öffnen. Im Telegram-Konto des Administrators die Bot-Erstellung bestätigen. Vorgeschlagenen Bot-Benutzernamen nicht ändern.
3. Nach der Übernahme erscheint die Bewohnerkarte mit **QR anzeigen**. Der Adapter lädt die Karte automatisch nach.
4. Falls die verwaltete Bot-Erstellung nicht klappt: beim Administrator in BotFather einen separaten Sendebot anlegen, dann bei diesem Bewohner **Token manuell zuordnen** wählen und ausschließlich dessen Token eintragen. Der Empfangsbot-Token ist hier falsch.
5. Persönlichen QR-Code anzeigen. Er enthält den Sendebot-Token, die individuellen Verschlüsselungsdaten und die Haushaltseinstellungen. Nur dem vorgesehenen Bewohner direkt zeigen, nicht teilen oder veröffentlichen. Die Einladung ist 15 Minuten gültig und kann nur einmal zur Registrierung verwendet werden.

## 3. App auf dem Smartphone einrichten

1. GeoCheck-APK installieren bzw. bei bestehender V2-Installation als Update installieren.
2. Einführung lesen, Sicherheitshinweis bestätigen. Profilbild auswählen: einer von 26 Avataren, Kamera oder Galerie. Bei einem Update kann das bestehende Profilbild weiterverwendet werden.
3. Persönlichen V3-QR-Code aus dem Adapter scannen und übernehmen. **Sendebot verbinden** wählen. Die App prüft die Bot-Identität; keine persönlichen Telegram-Daten erforderlich.
4. Heimatposition und Entfernungsradien kontrollieren. Die abgeleitete Adresse dient nur der Orientierung. Bei Bedarf Berechtigung für GPS erteilen.
5. Heim-WLAN auswählen, die aus dem QR-Code übernommenen Netzwerke prüfen oder **Nur GPS** auswählen. Die Verschlüsselungsdaten werden bereits aus der Einladung übernommen.
6. Benachrichtigungs- und Standortberechtigungen erteilen sowie zulässige Hintergrundaktivität prüfen. Bei restriktiven Akku-Einstellungen kann die Erkennung unzuverlässig werden.
7. **Verbindung testen**. Der Adapter zeigt die neue Anfrage automatisch in der Bewohnerkarte an. Administrator: **Freigeben** wählen, Sendebot-ID kontrollieren und bestätigen. Die App wartet auf die verschlüsselte Rückantwort von ioBroker. Erst nach gültiger Bestätigung ist die Einrichtung abgeschlossen.
8. **Überwachung starten**. Der Standortdienst läuft im Hintergrund, solange Android dies zulässt.

### Einblicke in die App

Die folgenden Abbildungen zeigen die weiterhin verwendete Bedienoberfläche aus der V2-Reihe; die Telegram-Anmeldung in V3 wurde durch die neue QR-/Sendebot-Einrichtung ersetzt.

| Profilbildauswahl | Überwachung | Einstellungen |
|---|---|---|
| ![26 Avatare](docs/screenshots/geocheck-v205-profilauswahl.png) | ![Überwachung](docs/screenshots/geocheck-v2-02-ueberwachung.png) | ![Einstellungen](docs/screenshots/geocheck-v2-03-einstellungen.png) |

## 4. GeoCheck im Alltag

| Status | Bedeutung |
|---|---|
| HOME | Im Heimradius oder gültige Heim-WLAN-Erkennung. |
| NEARBY | Innerhalb des Nahbereichs, außerhalb des Heimradius. |
| RETURNING | Im äußeren Radius und Bewegung in Richtung Heimat. |
| AWAY | Außerhalb der Zonen bzw. kein erkannter Heimweg. |
| UNKNOWN | Keine ausreichend zuverlässige oder aktuelle Information. |

Im Menü ⋮ stehen Diagnose, Benachrichtigungen, Heimnetzwerksuche, Nachrichtenverschlüsselung, App-Sicherheit, weitere Bewohner und Projektinformationen bereit. Diagnose zeigt den letzten GPS-Fix und letzten Versand, Bot-Verbindung sowie die Profilbild-Quittierung. Die Telegram-Versandbestätigung allein beweist nicht, dass ioBroker den Anwesenheitsstatus übernommen hat. Der einmalige Verbindungstest prüft dagegen die verschlüsselte Rückantwort.

### Datenpunkte, Historie und Visualisierung

Unter `geocheck.0.residents.<Bewohner>`:
- `status` (HOME, NEARBY, RETURNING, AWAY, UNKNOWN)
- `available` (true nur bei HOME)
- `last_seen` (Zeit der letzten gültigen Meldung)
- `source` (GPS, WIFI, BOTH, NONE)
- `history` (rollierende 48-h-Statushistorie in JSON)

Die Bewohnerkarte in ioBroker zeigt den Status, die letzte Meldung, das Profilbild sowie den Verlauf. Für VIS-1 und VIS-2 kann die GeoCheck-Bewohnerkarte aus den Webkomponenten verwendet werden, sofern die VIS-Version sie unterstützt. Den jeweiligen Historien-Datenpunkt auswählen. Für Details siehe [Adapter](https://github.com/peoples0815/ioBroker.geocheck).

## 5. Umstieg von V2 auf V3

1. Adapter und Bewohnerbestand sichern. Adapter V0.2.0 **zuerst** aktualisieren; bestehende V2-Registrierungen werden zunächst weiter akzeptiert.
2. Empfangsbot-Einstellungen testen. Einen neuen Testbewohner anlegen und den neuen Ablauf vollständig prüfen.
3. Bestehende Bewohner einzeln umstellen: **Neu registrieren**, Sendebot erstellen und persönlichen QR-Code generieren.
4. Neu signierte APK über der installierten App aktualisieren; nicht deinstallieren. Gleichbleibende Anwendungs-ID und derselbe bisherige Signaturschlüssel sind Voraussetzung.
5. Neue QR-Einladung scannen und einmalige Freigabe erneut abschließen. Lokal gespeicherte Profilbilder und Einstellungen bleiben beim regulären APK-Update erhalten, QR-Haushaltsdaten werden übernommen und müssen ggf. erneut bestätigt werden. Der Adapter erhält den Namen und die vorhandene 48-h-Historie.
6. Falls gewünscht, nach erfolgreichem Umstieg des jeweiligen Geräts die alte GeoCheck-Telegram-Benutzersitzung in Telegram unter Geräte beenden. Nicht die offizielle Telegram-App-Sitzung versehentlich abmelden.

Ein erneuter Verbindungsaufbau verwendet den vorhandenen Sendebot-Token. Die alte Telegram-Sicherheitsabfrage für persönliche Sitzungen gehört damit nicht mehr zum GeoCheck-Ablauf.

## 6. Hilfe bei Problemen

- **Kein Sendebot/QR:** Einstellungen testen, Link erneut öffnen, Namen nicht ändern. Bei fehlgeschlagener Erstellung einen separaten Bot-Token manuell zuordnen.
- **Telegram 409:** Andere Abfrageinstanz oder Webhook für denselben Bot stoppen.
- **Verbindungstest ohne Rückantwort:** Bot-zu-Bot-Modus für beide Bots, aktuelle Versionen, Internet, richtige Einladung und Freigabe prüfen. Bei abgelaufener Einladung neu registrieren.
- **UNKNOWN:** GPS-Genauigkeit, Hintergrundaktivität, WLAN-Berechtigungen, Internet und letzte Meldung in Diagnose prüfen.
- **APK installiert sich nicht:** Die APK muss mit demselben dauerhaften Signaturschlüssel signiert sein; kein Downgrade. Nicht vorschnell deinstallieren.
- **Gerät verloren:** Bewohner im Adapter sperren oder widerrufen. Verwaltete Bot-Tokens werden beim Widerruf nach Möglichkeit bei Telegram erneuert; manuell zugeordnete Token zusätzlich in BotFather widerrufen.

## Datenschutz

Anwesenheitsmeldungen und Profilbild werden mit individuellem AES-256-GCM-Schlüssel verschlüsselt. Telegram kennt dennoch Verbindungs- und Nachrichtenmetadaten. QR-Code und Sendebot-Token vertraulich behandeln. Das Smartphone speichert seinen Token verschlüsselt im Android-Keystore-Kontext. Der Adapter prüft den Botsender, die Registrierung, Nachrichtenintegrität und Zeitstempel. Zugriff auf den ioBroker-Adapter, Datenpunkte und den Rechner entsprechend beschränken.

## Versionshistorie und Kompatibilität


| Android-App | IoBroker-Anbindung | Änderungen für Anwender |
| --- | --- | --- |
| **V3.0.0** | **GeoCheck-Adapter V0.2.x** | Persönlicher Sendebot statt Telegram-Benutzersitzung, QR-Einrichtung ohne API-ID, API-Hash, Telefonnummer oder Code. |
| V2.0.5 | GeoCheck-Adapter V0.1.8 | 26 Avatare, übersichtliche Profilbildauswahl, Kamera und Galerie mit rundem Bildausschnitt, zusätzliche Diagnose der aktuellen Telegram-Sitzung. |
| V2.0.4 | GeoCheck-Adapter V0.1.8 empfohlen | Aktive WLAN-Suche, gezielte Berechtigungsabfrage, klare Hinweise bei fehlenden Freigaben, WLAN- und Standortdiensten; keine Hintergrundscans. |
| V2.0.3 | GeoCheck-Adapter V0.1.7 empfohlen | Einheitlicher App-Name GeoCheck, vollständige bebilderte Anwenderanleitung, hervorgehobener Sicherheitshinweis. |
| V2.0.2 | GeoCheck-Adapter V0.1.7 | Automatische verschlüsselte Profilbild-Synchronisierung und Diagnosebestätigung; Adapter mit 48-h-Historie und VIS-1/2-Karte. |
| V2.0.1 | GeoCheck-Adapter V0.1.5 oder neuer | Live-Freigabe, verschlüsselte Empfangsbestätigung und Wartephase bis zu fünf Minuten. |
| V2.0.0 | GeoCheck-Adapter V0.1.x | Direkte Telegram-Anbindung, persönliche QR-Einladungen, individueller AES-256-Schlüssel, ausdrückliche Benutzerfreigabe, neue Adapter-Datenpunkte, Sperren/Widerrufen/Löschen, Verbindungstest mit Adapter, separate Testinstallation. |
| V1.5.1 | JavaScript V1.2.1 / GEOCHECK1 | Projektinformationen unter „Über GeoCheck“. |
| V1.5.0 | JavaScript V1.2.1 | Einheitliche Oberfläche, QR-Einrichtungswahl, einstellbare App- und QR-Sicherheit. |
| V1.4.9 | JavaScript V1.2.1 | Mehrstufiger Einrichtungsassistent, Heimatposition und Entfernungsgruppen. |
| V1.4.2–V1.4.8 | JavaScript V1.2.1 | QR-Konfiguration, Benachrichtigungen, Verbindungstest und App-Sicherheit je nach Version. |
| V1.4.0–V1.4.1 | JavaScript V1.2.0 oder V1.2.1 | Verbindungstest und Benachrichtigungen je nach Version. |
| V1.3.x | JavaScript V1.1.0–V1.2.1 | Verschlüsselte Statusübertragung und Heim-WLAN-Erkennung. |
| V1.2.x und älter | Frühere PresenceCheck-Scripts | Frühe Testversionen, Standortstatus über Telegram und schrittweiser Ausbau. Nicht V2-kompatibel. |


V3 benötigt Adapter V0.2.x und eine neue persönliche V3-Einladung. V1-Skripte und V2-QR-Codes werden nicht mehr von der V3-App unterstützt. V3.0.0 ist eine Testversion; die neue Telegram-Bot-zu-Bot-Kommunikation muss live überprüft werden.

---

**GeoCheck – Dein Standort. Dein Smart Home.** · © 2026 peoples0815. Unabhängiges Projekt, kein offizielles Telegram-/ioBroker-Produkt. Es gelten die Projekt- und Drittanbieterlizenzen.
