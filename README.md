# GeoCheck

**Dein Standort. Dein Smart Home.** 
-----------------------------------
· Android V3.0.2 · empfohlen: ioBroker-Adapter V0.2.6 · Entwickler: peoples0815

> [!WARNING]
> **Nur für Komfortautomationen!** GeoCheck ist nicht für Alarmanlagen, Zutrittssteuerung, Personenschutz oder andere sicherheitskritische Zwecke geeignet. Standort, Netzverbindung und Android-Hintergrundbetrieb können ausfallen. UNKNOWN ist weder ein Beweis für Anwesenheit noch für Abwesenheit.

## Was ist GeoCheck?

GeoCheck ermittelt auf dem Smartphone, ob sich ein Bewohner zu Hause, in der Nähe, auf dem Heimweg oder außerhalb der konfigurierten Zonen befindet. GPS und optional Heim-WLAN werden lokal ausgewertet. Für die Anwesenheit werden nur Status, Zeit und Erkennungsquelle verschlüsselt an ioBroker übertragen – keine laufenden GPS-Koordinaten. Ein kleines Profilbild wird ebenfalls verschlüsselt synchronisiert.

Ab V3.0.0 läuft der Versand über die Telegram Bot API. Jedes Smartphone hat einen eigenen Sendebot; der Haushalt hat einen Empfangsbot. Der Empfangsbot wird ausschließlich vom GeoCheck-Adapter abgefragt. Für die App wird **kein persönliches Telegram-Konto**, keine Telegram-App auf dem Smartphone und kein Telegram-Anmeldecode benötigt. Der Administrator benötigt für die Bot-Erstellung ein nach den Telegram-Regeln zulässiges Konto. Kein MQTT, kein öffentlicher ioBroker-Port, kein zusätzlicher Telegram-Adapter.

## Voraussetzungen

> [!IMPORTANT]
> **Breaking Change:** GeoCheck V3 ist eine neue Anbindungsgeneration. Ab Adapter V0.2.2 werden keine alten V1-/V2-Nachrichten oder persönlichen Telegram-Benutzersitzungen mehr akzeptiert. Eine bereits eingerichtete V3-App muss beim Adapter-Update nicht erneut registriert werden. Noch nicht umgestellte Bewohner erhalten den Status UNKNOWN, bis sie einen eigenen V3-Sendebot eingerichtet haben.

| Voraussetzung | Administrator | Bewohner |
|---|---|---|
| Telegram-Konto und aktuelle Telegram-App zur Bot-Erstellung | Ja | Nein |
| API-ID, API-Hash, Telefonnummer oder Telegram-Anmeldecode in GeoCheck | Nein | Nein |
| Persönlicher Sendebot, verwaltet durch den Adapter | Richtet ihn ein | Wird per QR-Code übernommen |
| GeoCheck-App V3.0.2 | Falls selbst Bewohner | Ja |

- Android 8 oder neuer (mit Google Play-Diensten für die Standortermittlung).
- Internetzugang auf Smartphone und ioBroker, Standortberechtigung, bei Heim-WLAN genaue Standortfreigabe und gegebenenfalls Berechtigung für Geräte in der Nähe.
- ioBroker mit aktuellem Admin (mind. 7.8.20), js-controller ab 5, Node.js ab 20 und **GeoCheck-Adapter V0.2.6** (empfohlen, ausschließlich V3).
- Ein eigener Telegram-Empfangsbot, dessen Token nur im Adapter gespeichert wird. Nicht gleichzeitig mit einem anderen Adapter oder Webhook verwenden.
- Bewohner müssen über die Standortauswertung und den Zweck informiert sein.

## 1. Empfangsbot einmalig einrichten

1. Im Telegram-Konto des Administrators [@BotFather](https://t.me/BotFather) öffnen und `/newbot` eingeben.
2. Anzeigename und freien Benutzernamen vergeben, der auf `bot` endet. Bestehende GeoCheck-Empfangsbots können weiterverwendet werden.
3. Bot-Token kopieren und ausschließlich in ioBroker eintragen. Niemals in GitHub, Nachrichten oder Screenshots veröffentlichen.
4. GeoCheck-Adapter installieren bzw. aktualisieren, unter **Instanzen → geocheck.0 → Einstellungen** den Token eintragen. Empfangsbot in Telegram einmal mit **Start** öffnen und `/id` senden. Die zurückgemeldete eigene Telegram-ID des Administrators in ioBroker eintragen. Ohne ID bleibt die QR-Alternative.
5. Heimatposition in den allgemeinen ioBroker-Systemeinstellungen hinterlegen. Entfernungsradien und optional Heim-WLAN-SSIDs im Adapter konfigurieren.
6. Speichern und Adapter starten. **Gespeicherte Einstellungen testen** wählen. Der Adapter aktiviert Bot-zu-Bot-Kommunikation und Bot-Verwaltung über die offizielle Bot API.

Die verwendeten Telegram-Funktionen sind unter [Telegram-Bots](https://core.telegram.org/bots/features) und [Bot API](https://core.telegram.org/bots/api) dokumentiert. Die Bot-Erstellung wurde im praktischen Einsatz ausprobiert; prüfe trotzdem mit einem Testbewohner, ob der anschließende Verbindungstest und die Anwesenheitsübertragung in deinem Haushalt zuverlässig funktionieren.

## 2. Bewohner und Sendebot anlegen

### Schritt A: Sendebot erstellen (Administrator)

1. Im Adapter den Tab **Bewohner** öffnen, **Bewohner hinzufügen** anklicken, Namen eingeben und **Sendebot vorbereiten** wählen. Bereits deaktivierte Altbewohner erhalten stattdessen über **Neue Einladung** ihren V3-Sendebot.
2. Bei hinterlegter Administrator-ID erscheint im privaten Telegram-Chat des Empfangsbots eine Schaltfläche **Sendebot erstellen – Name**. Anklicken und die Erstellung in Telegram bestätigen. Den vorgeschlagenen Bot-Benutzernamen nicht ändern.
3. Der Adapter übernimmt den Sendebot-Token automatisch. Während des geöffneten Dialogs wird der Fortschritt alle fünf Sekunden aktualisiert. Ist die Übernahme abgeschlossen, erscheint die Einrichtungs-QR-Freigabe im Adapter und eine Telegram-Bestätigung.
4. Bei fehlender Zustellung: Telegram-ID prüfen, im Empfangsbot Start drücken und nach mindestens 30 Sekunden erneut senden. Unter **Alternative: QR-Code / Link** steht der bisherige Weg zur Verfügung: mit der normalen Kamera des Administrator-Smartphones scannen bzw. Link in Telegram öffnen.
5. Bei fehlgeschlagener Übernahme eines bereits erkannten Bots **Übernahme erneut versuchen** wählen, statt einen neuen Bot zu erstellen. Wie schnell Telegram den eigenen Erstellungsdialog lädt, kann der Adapter nicht beeinflussen.

### Schritt B: Einrichtungs-QR anzeigen (Administrator)

1. Nach der erfolgreichen Bot-Erstellung **GeoCheck-QR anzeigen** im Dialog wählen. Alternativ über das Drei-Punkte-Menü des Bewohners **QR anzeigen** wählen.
2. Diesen persönlichen QR-Code direkt dem vorgesehenen Bewohner zeigen. Er enthält den Sendebot-Token, die individuellen Verschlüsselungsdaten und die Haushaltseinstellungen. Die Einladung ist 15 Minuten gültig und nur einmal zur Registrierung verwendbar.
3. Falls die verwaltete Bot-Erstellung nicht klappt: in BotFather einen separaten Sendebot anlegen und über **Sendebot-Token zuordnen** diesem Bewohner zuweisen. Nicht den Empfangsbot-Token verwenden.

> [!IMPORTANT]
> **Normalerweise nur ein QR-Code:** Der Administrator erstellt den Bot direkt im Telegram-Chat. Der persönliche GeoCheck-QR wird anschließend in der App des Bewohners gescannt. Nur wenn die QR-/Link-Alternative zur Bot-Erstellung benutzt wird, gibt es zwei unterschiedliche QR-Codes. Beide nicht veröffentlichen; der persönliche QR enthält vertrauliche Zugangsdaten.

## 3. App auf dem Smartphone einrichten

1. Die aktuelle signierte GeoCheck-APK aus einer vertrauenswürdigen Quelle des Projekts beziehen (z. B. aus einer bereitgestellten [GitHub-Veröffentlichung](https://github.com/peoples0815/GeoCheck/releases)). Die APK installieren bzw. bei einer bestehenden, gleich signierten Installation als Update installieren. Android kann eine Bestätigung zur Installation aus dieser Quelle verlangen.
2. Einführung lesen, Sicherheitshinweis bestätigen. Profilbild auswählen: einer von 26 Avataren, Kamera oder Galerie. Bei einem Update kann das bestehende Profilbild weiterverwendet werden.
3. **Mit ioBroker verbinden → QR-Code scannen** wählen, den persönlichen V3-Einrichtungs-QR aus dem Adapter scannen und übernehmen. **Sendebot verbinden** wählen. Die App prüft die Bot-Identität; keine persönlichen Telegram-Daten erforderlich.
4. Heimatposition und Entfernungsradien kontrollieren. Die abgeleitete Adresse dient nur der Orientierung. Bei Bedarf Berechtigung für GPS erteilen.
5. Heim-WLAN auswählen, die aus dem QR-Code übernommenen Netzwerke prüfen oder **Nur GPS** auswählen. Die Verschlüsselungsdaten werden bereits aus der Einladung übernommen.
6. Benachrichtigungs- und Standortberechtigungen erteilen sowie zulässige Hintergrundaktivität prüfen. Bei restriktiven Akku-Einstellungen kann die Erkennung unzuverlässig werden.
7. **Verbindung testen**. Der Adapter zeigt die neue Anfrage automatisch in der Bewohnerkarte an. Administrator: **Freigeben** wählen, Sendebot-ID kontrollieren und bestätigen. Die App wartet auf die verschlüsselte Rückantwort von ioBroker. Erst nach gültiger Bestätigung ist die Einrichtung abgeschlossen.
8. **Überwachung starten**. Der Standortdienst läuft im Hintergrund, solange Android dies zulässt.

### Einblicke in die App

Die folgenden vorhandenen Designvorschauen zeigen Profilbildauswahl, Überwachung und Einstellungen, wie sie in GeoCheck weiterverwendet werden. Es sind keine neu aufgenommenen V3-Screenshots; ältere Telegram-Anmeldedetails entsprechen nicht mehr dem aktuellen Ablauf.

| Profilbildauswahl | Überwachung | Einstellungen |
|---|---|---|
| ![26 Avatare](docs/screenshots/geocheck-v205-profilauswahl.png) | ![Überwachung](docs/screenshots/geocheck-v2-02-ueberwachung.png) | ![Einstellungen](docs/screenshots/geocheck-v2-03-einstellungen.png) |

<details>
<summary>Frühere Designvorschau des Einrichtungsassistenten (V2, nur zur Orientierung)</summary>

![Frühere Einrichtung – die persönliche Telegram-Anmeldung ist in V3 entfallen](docs/screenshots/geocheck-v2-01-einrichtung.png)

</details>

### Entfernungsradien und fließende Übergänge

Im gestoppten Zustand können unter **Entfernungseinstellungen** alle drei Radien in ganzen Metern angepasst werden. Der Heimradius beträgt mindestens 50 m, wenn mindestens ein Heim-WLAN in GeoCheck eingerichtet ist, sonst mindestens 100 m. Die Mindestradien hängen von der Konfiguration ab, nicht davon, ob unterwegs gerade eine WLAN-Verbindung besteht. Wird „Nur GPS“ gewählt, muss ein kleinerer Heimradius korrigiert werden. Ungültige Eingaben werden rot umrandet und direkt unter dem betreffenden Feld erklärt; die Überwachung kann erst mit gültigen, aufsteigenden Radien gestartet werden.

GeoCheck verwendet bei verwertbaren GPS-Messungen eine Hysterese an allen drei Radien. Beim ersten Fix gilt der eingegebene Radius; beim Wechsel einer Zone gilt ein kleiner Abstand auf beiden Seiten der Grenze (10 % des Radius, höchstens 50 m, zusätzlich begrenzt bei nah beieinanderliegenden Radien). Bei 50 m Heimradius und den üblichen weiteren Radien gilt beispielsweise: 40 m sind HOME, bei Bewegung nach außen bleibt HOME bis einschließlich 55 m, bei der Rückkehr wird HOME ab 45 m wieder erkannt. Dadurch entsteht durch normales Pendeln an der Grenze kein ständiger Statuswechsel. Fehlende, alte oder nicht ausreichend genaue GPS-Messungen können weiterhin UNKNOWN ergeben; die Erkennung ist keine exakte Ortsbestimmung.

## 4. GeoCheck im Alltag

| Status | Bedeutung |
|---|---|
| HOME | Im Heimradius oder gültige Heim-WLAN-Erkennung. |
| NEARBY | Innerhalb des Nahbereichs, außerhalb des Heimradius. |
| RETURNING | Im äußeren Radius und Bewegung in Richtung Heimat. |
| AWAY | Außerhalb der Zonen bzw. kein erkannter Heimweg. |
| UNKNOWN | Keine ausreichend zuverlässige oder aktuelle Information. |

Im Menü ⋮ stehen Diagnose, Benachrichtigungen, Heimnetzwerksuche, Nachrichtenverschlüsselung, App-Sicherheit, weitere Bewohner und Projektinformationen bereit. Diagnose zeigt den letzten GPS-Fix und letzten Versand, Bot-Verbindung sowie die Profilbild-Quittierung. Die Telegram-Versandbestätigung allein beweist nicht, dass ioBroker den Anwesenheitsstatus übernommen hat. Der einmalige Verbindungstest prüft dagegen die verschlüsselte Rückantwort.

### Updates der App

GeoCheck prüft bei laufender App oder aktiver Überwachung höchstens alle drei Tage, ob auf [GitHub Releases](https://github.com/peoples0815/GeoCheck/releases/latest) eine neuere offizielle Version mit APK veröffentlicht wurde. Entwürfe und Vorabversionen werden nicht angeboten. Bei einer vollständig beendeten App findet keine eigenständige Hintergrundprüfung statt.

- Ein schmaler Hinweis erscheint oben in der App. Bei erlaubten Android-Benachrichtigungen kann zusätzlich eine Update-Benachrichtigung erscheinen.
- **Änderungen** klappt die Versionshinweise auf. **Später** unterdrückt weitere automatische Hinweise zu dieser Version.
- Über **⋮ → Auf Updates prüfen** kannst du jederzeit manuell prüfen, auch nach „Später“.
- **Herunterladen** öffnet die offizielle APK im Browser. Android übernimmt die Installation nach deiner Bestätigung. Bei gleicher App-ID und unverändertem Signaturschlüssel bleiben die Einstellungen und Registrierung erhalten. Die Erlaubnis zur Installation aus dieser Quelle kann erforderlich sein; Play Protect sollte aktiviert bleiben. Prüfe danach, ob die Überwachung aktiv ist.

Neue Designvorschauen für die Update-Funktion und den animierten Sperrbildschirm (keine Geräte-Screenshots):

| Update-Hinweis und Details | Sperrbildschirm |
|---|---|
| ![Update-Design](docs/screenshots/geocheck-v302-updates.png) | ![Sperrbildschirm-Design](docs/screenshots/geocheck-v302-sperrbildschirm.png) |

### Datenpunkte, Historie und Visualisierung

Unter `geocheck.0.residents.<Bewohner>`:
- `status` (HOME, NEARBY, RETURNING, AWAY, UNKNOWN)
- `available` (true nur bei HOME)
- `last_seen` (Zeit der letzten gültigen Meldung)
- `source` (GPS, WIFI, BOTH, NONE)
- `history` (rollierende 48-h-Statushistorie in JSON)

Die Bewohnerkarte in ioBroker zeigt den Status, die letzte Meldung, das Profilbild sowie den Verlauf. Für VIS-1 und VIS-2 kann die GeoCheck-Bewohnerkarte aus den Webkomponenten verwendet werden, sofern die VIS-Version sie unterstützt. Den jeweiligen Historien-Datenpunkt auswählen. Für Details siehe [Adapter](https://github.com/peoples0815/ioBroker.geocheck).

## 5. Umstieg von V2 auf V3

1. Adapter und Bewohnerbestand sichern. Adapter V0.2.6 aktualisieren. **Achtung: ab diesem Update sind alle alten persönlichen Telegram-Registrierungen sofort deaktiviert.**
2. Alte Bewohner werden im Adapter als **V3-Neuregistrierung erforderlich** angezeigt (bereits widerrufene oder abgelaufene Einträge bleiben deaktiviert). Ihre bisherigen Namen, Datenpunkte, Bilder und vorhandene 48-h-Historie bleiben erhalten; ihr Anwesenheitsstatus wird UNKNOWN.
3. Für jeden alten Bewohner **Neue Einladung** auswählen, einen Sendebot nach Abschnitt 2 erstellen und den persönlichen QR-Code anzeigen. Bereits freigegebene V3-Bewohner benötigen keine neue Einladung.
4. Die dauerhaft signierte V3-APK über der installierten App aktualisieren; nicht deinstallieren. Gleichbleibende Anwendungs-ID und derselbe bisherige Signaturschlüssel sind Voraussetzung.
5. Neue QR-Einladung scannen und Freigabe erneut abschließen. Lokal gespeicherte Profilbilder und Einstellungen bleiben beim regulären APK-Update erhalten; QR-Haushaltsdaten werden übernommen und müssen ggf. erneut bestätigt werden.
6. Nach erfolgreicher Umstellung kann die alte GeoCheck-Telegram-Benutzersitzung in Telegram unter Geräte beendet werden. Nicht die offizielle Telegram-App-Sitzung versehentlich abmelden.

Ein erneuter Verbindungsaufbau verwendet den vorhandenen Sendebot-Token. Die alte Telegram-Sicherheitsabfrage für persönliche Sitzungen gehört damit nicht mehr zum GeoCheck-Ablauf.

## 6. Hilfe bei Problemen

- **Kein QR für Bot-Erstellung:** Adapter mindestens in der aktuellen Version V0.2.6 verwenden. Browser aktualisieren und den Bewohnerdialog erneut öffnen.
- **Telegram öffnet sich erst im Browser:** Link kopieren und innerhalb von Telegram unter Gespeicherte Nachrichten öffnen. Bei längerem Laden den Bewohnerstatus in ioBroker prüfen; ist der Bot erkannt, direkt mit dem GeoCheck-QR fortfahren.
- **Sendebot nicht erkannt:** Einstellungen testen, vorgeschlagenen Namen und Administrator-ID prüfen, ggf. den separaten Sendebot-Token im Adapter manuell zuordnen.
- **V3-Neuregistrierung erforderlich:** Alter Bewohner ist deaktiviert. Neue Einladung und V3-QR-Code aus dem Adapter verwenden.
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
| **V3.0.2** | **GeoCheck-Adapter V0.2.6 empfohlen** | Drei-Tage-Updateprüfung, manuelle Prüfung, Versionshinweise, überspringbare Update-Hinweise, überarbeitetes Menü und animierter Sperrbildschirm. |
| V3.0.1 | **GeoCheck-Adapter V0.2.5 empfohlen** | Ganzzahlige Radien, Mindestheimradius 50 m bei eingerichtetem Heim-WLAN / 100 m bei Nur GPS, Feldfehler und fließende GPS-Übergänge mit Hysterese. |
| V3.0.0 | GeoCheck-Adapter V0.2.4 | Persönlicher Sendebot statt Telegram-Benutzersitzung, QR-Einrichtung ohne API-ID, API-Hash, Telefonnummer oder Code; ab Adapter V0.2.1 Bot-Erstellungs-QR, ab V0.2.2 ausschließlich V3; ab Adapter V0.2.3 direkte Sendebot-Erstellung im Administrator-Chat; V0.2.4 korrigiert die Empfangsanzeige und ergänzt /id (keine neue APK nötig). |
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


V3 benötigt den GeoCheck-Adapter der V0.2-Reihe; für QR-Einladungen mit Heimradien unter 100 m wird App V3.0.1 benötigt. Bestehende V3-Registrierungen bleiben kompatibel; für Neuinstallationen wird V0.2.6 empfohlen. Die Einträge zur V1- und V2-Historie sind rein informativ und beschreiben keine aktuelle Kompatibilität. V3.0.2 setzt die bestehende V3-Registrierung fort. Prüfe Standortüberwachung und Nachrichtenempfang auf deinen Geräten in der eigenen Installation.

---

**GeoCheck – Dein Standort. Dein Smart Home.** · © 2026 peoples0815. Unabhängiges Projekt, kein offizielles Telegram-/ioBroker-Produkt. Es gelten die Projekt- und Drittanbieterlizenzen.
