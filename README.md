# <img src="admin/iodaho.svg" width="44" height="44" align="middle" alt="ioDaho-Logo"> ioDaho

**Anwesenheitserkennung für dein smartes „Dahoam“**
· Android V1.0.0 · ioBroker-Adapter V1.0.0 · Entwickler: peoples0815

> [!WARNING]
> **Nur für Komfortautomationen!** ioDaho ist nicht für Alarmanlagen, Zutrittssteuerung, Personenschutz oder andere sicherheitskritische Zwecke geeignet. Standort, Netzverbindung und Android-Hintergrundbetrieb können ausfallen. UNKNOWN ist weder ein Beweis für Anwesenheit noch für Abwesenheit.

## Was ist ioDaho?

ioDaho ermittelt auf dem Smartphone, ob sich ein Bewohner zu Hause, in der Nähe, auf dem Heimweg oder außerhalb der konfigurierten Zonen befindet. GPS und optional Heim-WLAN werden lokal ausgewertet. Für die Anwesenheit werden nur Status, Zeit und Erkennungsquelle verschlüsselt an ioBroker übertragen – keine laufenden GPS-Koordinaten. Ein kleines Profilbild wird ebenfalls verschlüsselt synchronisiert.

Der Versand läuft über die Telegram Bot API. Jedes Smartphone hat einen eigenen Sendebot; der Haushalt hat einen Empfangsbot. Der Empfangsbot wird ausschließlich vom ioDaho-Adapter abgefragt. Für die App wird **kein persönliches Telegram-Konto**, keine Telegram-App auf dem Smartphone und kein Telegram-Anmeldecode benötigt. Der Administrator benötigt für die Bot-Erstellung ein nach den Telegram-Regeln zulässiges Konto. Kein MQTT, kein öffentlicher ioBroker-Port, kein zusätzlicher Telegram-Adapter.

## Voraussetzungen

> [!IMPORTANT]
> **Kompatibilität:** ioDaho verwendet ausschließlich persönliche Sendebots. Alte persönliche Telegram-Benutzersitzungen und frühere Script-Nachrichten werden nicht unterstützt. Bestehende freigegebene Sendebot-Registrierungen aus GeoCheck können beim Umstieg übernommen werden (siehe Abschnitt 5).

| Voraussetzung | Administrator | Bewohner |
|---|---|---|
| Telegram-Konto und aktuelle Telegram-App zur Bot-Erstellung | Ja | Nein |
| API-ID, API-Hash, Telefonnummer oder Telegram-Anmeldecode in ioDaho | Nein | Nein |
| Persönlicher Sendebot, verwaltet durch den Adapter | Richtet ihn ein | Wird per QR-Code übernommen |
| ioDaho-App V1.0.0 | Falls selbst Bewohner | Ja |

- Android 8 oder neuer (mit Google Play-Diensten für die Standortermittlung).
- Internetzugang auf Smartphone und ioBroker, Standortberechtigung, bei Heim-WLAN genaue Standortfreigabe und gegebenenfalls Berechtigung für Geräte in der Nähe.
- ioBroker mit aktuellem Admin (mind. 7.8.20), js-controller ab 5, Node.js ab 20 und **ioDaho-Adapter V1.0.0**.
- Ein eigener Telegram-Empfangsbot, dessen Token nur im Adapter gespeichert wird. Nicht gleichzeitig mit einem anderen Adapter oder Webhook verwenden.
- Bewohner müssen über die Standortauswertung und den Zweck informiert sein.

## 1. Empfangsbot einmalig einrichten

1. Im Telegram-Konto des Administrators [@BotFather](https://t.me/BotFather) öffnen und `/newbot` eingeben.
2. Anzeigename und freien Benutzernamen vergeben, der auf `bot` endet. Bestehende ioDaho-Empfangsbots können weiterverwendet werden.
3. Bot-Token kopieren und ausschließlich in ioBroker eintragen. Niemals in GitHub, Nachrichten oder Screenshots veröffentlichen.
4. [ioDaho-Adapter](https://github.com/peoples0815/ioBroker.iodaho) installieren bzw. aktualisieren, unter **Instanzen → iodaho.0 → Einstellungen** den Token eintragen. Empfangsbot in Telegram einmal mit **Start** öffnen und `/id` senden. Die zurückgemeldete eigene Telegram-ID des Administrators in ioBroker eintragen. Ohne ID bleibt die QR-Alternative.
5. Heimatposition in den allgemeinen ioBroker-Systemeinstellungen hinterlegen. Entfernungsradien und optional Heim-WLAN-SSIDs im Adapter konfigurieren.
6. Speichern und Adapter starten. **Gespeicherte Einstellungen testen** wählen. Der Adapter aktiviert Bot-zu-Bot-Kommunikation und Bot-Verwaltung über die offizielle Bot API.

Die verwendeten Telegram-Funktionen sind unter [Telegram-Bots](https://core.telegram.org/bots/features) und [Bot API](https://core.telegram.org/bots/api) dokumentiert. Die Bot-Erstellung wurde im praktischen Einsatz ausprobiert; prüfe trotzdem mit einem Testbewohner, ob der anschließende Verbindungstest und die Anwesenheitsübertragung in deinem Haushalt zuverlässig funktionieren.

## 2. Bewohner und Sendebot anlegen

### Schritt A: Sendebot erstellen (Administrator)

1. Im Adapter den Tab **Bewohner** öffnen, **Bewohner hinzufügen** anklicken, Namen eingeben und **Sendebot vorbereiten** wählen. Bereits deaktivierte Altbewohner erhalten stattdessen über **Neue Einladung** ihren persönlichen Sendebot.
2. Bei hinterlegter Administrator-ID erscheint im privaten Telegram-Chat des Empfangsbots eine Schaltfläche **Sendebot erstellen – Name**. Anklicken und die Erstellung in Telegram bestätigen. Den vorgeschlagenen Bot-Benutzernamen nicht ändern.
3. Der Adapter übernimmt den Sendebot-Token automatisch. Während des geöffneten Dialogs wird der Fortschritt alle fünf Sekunden aktualisiert. Ist die Übernahme abgeschlossen, erscheint die Einrichtungs-QR-Freigabe im Adapter und eine Telegram-Bestätigung.
4. Bei fehlender Zustellung: Telegram-ID prüfen, im Empfangsbot Start drücken und nach mindestens 30 Sekunden erneut senden. Unter **Alternative: QR-Code / Link** steht der bisherige Weg zur Verfügung: mit der normalen Kamera des Administrator-Smartphones scannen bzw. Link in Telegram öffnen.
5. Bei fehlgeschlagener Übernahme eines bereits erkannten Bots **Übernahme erneut versuchen** wählen, statt einen neuen Bot zu erstellen. Wie schnell Telegram den eigenen Erstellungsdialog lädt, kann der Adapter nicht beeinflussen.

### Schritt B: Einrichtungs-QR anzeigen (Administrator)

1. Nach der erfolgreichen Bot-Erstellung **ioDaho-QR anzeigen** im Dialog wählen. Alternativ über das Drei-Punkte-Menü des Bewohners **QR anzeigen** wählen.
2. Diesen persönlichen QR-Code direkt dem vorgesehenen Bewohner zeigen. Er enthält den Sendebot-Token, die individuellen Verschlüsselungsdaten und die Haushaltseinstellungen. Die Einladung ist 15 Minuten gültig und nur einmal zur Registrierung verwendbar.
3. Falls die verwaltete Bot-Erstellung nicht klappt: in BotFather einen separaten Sendebot anlegen und über **Sendebot-Token zuordnen** diesem Bewohner zuweisen. Nicht den Empfangsbot-Token verwenden.

> [!IMPORTANT]
> **Normalerweise nur ein QR-Code:** Der Administrator erstellt den Bot direkt im Telegram-Chat. Der persönliche ioDaho-QR wird anschließend in der App des Bewohners gescannt. Nur wenn die QR-/Link-Alternative zur Bot-Erstellung benutzt wird, gibt es zwei unterschiedliche QR-Codes. Beide nicht veröffentlichen; der persönliche QR enthält vertrauliche Zugangsdaten.

## 3. App auf dem Smartphone einrichten

1. Die aktuelle signierte ioDaho-APK aus einer vertrauenswürdigen Quelle des Projekts beziehen (z. B. aus einer bereitgestellten [GitHub-Veröffentlichung](https://github.com/peoples0815/ioDaho/releases)). Die APK installieren bzw. bei einer bestehenden, gleich signierten Installation als Update installieren. Android kann eine Bestätigung zur Installation aus dieser Quelle verlangen.
2. Einführung lesen, Sicherheitshinweis bestätigen. Profilbild auswählen: einer von 26 Avataren, Kamera oder Galerie. Bei einem Update kann das bestehende Profilbild weiterverwendet werden.
3. **Mit ioBroker verbinden → QR-Code scannen** wählen, den persönlichen Einrichtungs-QR aus dem Adapter scannen und übernehmen. **Sendebot verbinden** wählen. Die App prüft die Bot-Identität; keine persönlichen Telegram-Daten erforderlich.
4. Heimatposition und Entfernungsradien kontrollieren. Die abgeleitete Adresse dient nur der Orientierung. Bei Bedarf Berechtigung für GPS erteilen.
5. Heim-WLAN auswählen, die aus dem QR-Code übernommenen Netzwerke prüfen oder **Nur GPS** auswählen. Die Verschlüsselungsdaten werden bereits aus der Einladung übernommen.
6. Benachrichtigungs- und Standortberechtigungen erteilen sowie zulässige Hintergrundaktivität prüfen. Bei restriktiven Akku-Einstellungen kann die Erkennung unzuverlässig werden.
7. **Verbindung testen**. Der Adapter zeigt die neue Anfrage automatisch in der Bewohnerkarte an. Administrator: **Freigeben** wählen, Sendebot-ID kontrollieren und bestätigen. Die App wartet auf die verschlüsselte Rückantwort von ioBroker. Erst nach gültiger Bestätigung ist die Einrichtung abgeschlossen.
8. **Überwachung starten**. Der Standortdienst läuft im Hintergrund, solange Android dies zulässt.

### Einblicke in die App (Designvorschauen)

Die folgenden vorhandenen Designvorschauen zeigen Profilbildauswahl, Überwachung und Einstellungen, wie sie in ioDaho weiterverwendet werden. Die Bilder stammen aus der Entwicklungsphase unter dem Namen GeoCheck; sie zeigen das unveränderte Design, aber nicht die neue Beschriftung. Ältere Telegram-Anmeldedetails entsprechen nicht mehr dem aktuellen Ablauf.

| Profilbildauswahl | Überwachung | Einstellungen |
|---|---|---|
| ![26 Avatare](docs/screenshots/geocheck-v205-profilauswahl.png) | ![Überwachung](docs/screenshots/geocheck-v2-02-ueberwachung.png) | ![Einstellungen](docs/screenshots/geocheck-v2-03-einstellungen.png) |

<details>
<summary>Frühere Designvorschau des Einrichtungsassistenten (nur zur Orientierung)</summary>

![Frühere Einrichtung – die persönliche Telegram-Anmeldung ist entfallen](docs/screenshots/geocheck-v2-01-einrichtung.png)

</details>

### Entfernungsradien und fließende Übergänge

Im gestoppten Zustand können unter **Entfernungseinstellungen** alle drei Radien in ganzen Metern angepasst werden. Der Heimradius beträgt mindestens 50 m, wenn mindestens ein Heim-WLAN in ioDaho eingerichtet ist, sonst mindestens 100 m. Die Mindestradien hängen von der Konfiguration ab, nicht davon, ob unterwegs gerade eine WLAN-Verbindung besteht. Wird „Nur GPS“ gewählt, muss ein kleinerer Heimradius korrigiert werden. Ungültige Eingaben werden rot umrandet und direkt unter dem betreffenden Feld erklärt; die Überwachung kann erst mit gültigen, aufsteigenden Radien gestartet werden.

ioDaho verwendet bei verwertbaren GPS-Messungen eine Hysterese an allen drei Radien. Beim ersten Fix gilt der eingegebene Radius; beim Wechsel einer Zone gilt ein kleiner Abstand auf beiden Seiten der Grenze (10 % des Radius, höchstens 50 m, zusätzlich begrenzt bei nah beieinanderliegenden Radien). Bei 50 m Heimradius und den üblichen weiteren Radien gilt beispielsweise: 40 m sind HOME, bei Bewegung nach außen bleibt HOME bis einschließlich 55 m, bei der Rückkehr wird HOME ab 45 m wieder erkannt. Dadurch entsteht durch normales Pendeln an der Grenze kein ständiger Statuswechsel. Fehlende, alte oder nicht ausreichend genaue GPS-Messungen können weiterhin UNKNOWN ergeben; die Erkennung ist keine exakte Ortsbestimmung.

## 4. ioDaho im Alltag

### Anwesenheitsverlauf (48 Stunden)

Im Übersichtsbildschirm lässt sich **Anwesenheitsverlauf · 48 h** wie Heimatposition und Entfernungseinstellungen aufklappen. Standardmäßig ist der Bereich eingeklappt. Geöffnet zeigt ein kompakter farbiger Zeitstrahl die **letzten 48 Stunden** für dieses Smartphone. Zu Hause, in der Nähe, auf dem Heimweg, abwesend und unbekannt sind farblich unterscheidbar. Hellgrau kennzeichnet Zeiträume ohne Aufzeichnung (z. B. bei gestoppter Überwachung oder ausgefallenem Dienst). Die Historie beginnt mit der ersten Auswertung nach Installation oder Update; ältere Adapterdaten werden nicht rückwirkend importiert.

Es werden nur lokale Statuswechsel und ein letzter Auswertungszeitpunkt gespeichert, keine GPS-Koordinaten. Es entstehen keine zusätzlichen Telegram-Nachrichten oder ioBroker-Datenpunkte. Der Verlauf bleibt bei einem Neustart bzw. Update und gleicher Bewohnerzuordnung erhalten. Der Zeitstrahl ist auf 48 Stunden begrenzt. Bei laufender Auswertung werden ältere Einträge entfernt; maximal 2.048 Statuswechsel werden gespeichert. Bei außergewöhnlich vielen Wechseln können ältere Abschnitte fehlen. Die Historie der Bewohnerkarte im Adapter bleibt davon unabhängig.

| Status | Bedeutung |
|---|---|
| HOME | Im Heimradius oder gültige Heim-WLAN-Erkennung. |
| NEARBY | Innerhalb des Nahbereichs, außerhalb des Heimradius. |
| RETURNING | Im äußeren Radius und Bewegung in Richtung Heimat. |
| AWAY | Außerhalb der Zonen bzw. kein erkannter Heimweg. |
| UNKNOWN | Keine ausreichend zuverlässige oder aktuelle Information. |

Im Menü ⋮ stehen Diagnose, Benachrichtigungen, Heimnetzwerksuche, Nachrichtenverschlüsselung, App-Sicherheit, weitere Bewohner und Projektinformationen bereit. Diagnose zeigt den letzten GPS-Fix und letzten Versand, Bot-Verbindung sowie die Profilbild-Quittierung. Die Telegram-Versandbestätigung allein beweist nicht, dass ioBroker den Anwesenheitsstatus übernommen hat. Der einmalige Verbindungstest prüft dagegen die verschlüsselte Rückantwort.

### Updates der App

ioDaho prüft bei laufender App oder aktiver Überwachung höchstens alle drei Tage, ob auf [GitHub Releases](https://github.com/peoples0815/ioDaho/releases/latest) eine neuere offizielle Version mit APK veröffentlicht wurde. Entwürfe und Vorabversionen werden nicht angeboten. Bei einer vollständig beendeten App findet keine eigenständige Hintergrundprüfung statt.

- Ein schmaler Hinweis erscheint oben in der App. Bei erlaubten Android-Benachrichtigungen kann zusätzlich eine Update-Benachrichtigung erscheinen.
- **Änderungen** klappt die Versionshinweise auf. **Später** unterdrückt weitere automatische Hinweise zu dieser Version.
- Über **⋮ → Auf Updates prüfen** kannst du jederzeit manuell prüfen, auch nach „Später“.
- **Herunterladen** öffnet die offizielle APK im Browser. Android übernimmt die Installation nach deiner Bestätigung. Bei gleicher App-ID und unverändertem Signaturschlüssel bleiben die Einstellungen und Registrierung erhalten. Die Erlaubnis zur Installation aus dieser Quelle kann erforderlich sein; Play Protect sollte aktiviert bleiben. Prüfe danach, ob die Überwachung aktiv ist.

Designvorschauen für die Update-Funktion und den animierten Sperrbildschirm (Entwicklungsstand GeoCheck, keine Geräte-Screenshots):

| Update-Hinweis und Details | Sperrbildschirm |
|---|---|
| ![Update-Design](docs/screenshots/geocheck-v302-updates.png) | ![Sperrbildschirm-Design](docs/screenshots/geocheck-v302-sperrbildschirm.png) |

### Datenpunkte, Historie und Visualisierung

Unter `iodaho.0.residents.<Bewohner>`:
- `status` (HOME, NEARBY, RETURNING, AWAY, UNKNOWN)
- `available` (true nur bei HOME)
- `last_seen` (Zeit der letzten gültigen Meldung)
- `source` (GPS, WIFI, BOTH, NONE)
- `history` (rollierende 48-h-Statushistorie in JSON)

Die Bewohnerkarte in ioBroker zeigt den Status, die letzte Meldung, das Profilbild sowie den Verlauf. Für VIS-1 und VIS-2 kann die ioDaho-Bewohnerkarte aus den Webkomponenten verwendet werden, sofern die VIS-Version sie unterstützt. Den jeweiligen Historien-Datenpunkt auswählen. Für Details siehe [Adapter](https://github.com/peoples0815/ioBroker.iodaho).

## 5. Umstieg von GeoCheck zu ioDaho

Für Neuinstallationen ist dieser Abschnitt nicht erforderlich.

1. ioBroker inklusive Instanzdaten sichern. Die bisherige GeoCheck-Instanz nicht deinstallieren. Die alte Instanz vollständig deaktivieren und den [neuen ioDaho-Adapter](https://github.com/peoples0815/ioBroker.iodaho) installieren. Die Übernahme wie in dessen Anleitung beschrieben vor dem ersten Start einschalten.
2. Bestehende Sendebot-Registrierungen bleiben bei erfolgreicher Bestandsübernahme erhalten; es ist keine erneute Freigabe erforderlich. Alte persönliche Telegram-Benutzerregistrierungen werden weiterhin nicht akzeptiert und benötigen eine neue Sendebot-Einladung.
3. Die erste signierte ioDaho-APK **manuell** aus dem neuen [GitHub-Repository](https://github.com/peoples0815/ioDaho/releases/latest) herunterladen und als Update über GeoCheck installieren. Der alte automatische Updatecheck kennt das neue Repository noch nicht. Die sichtbare Version beginnt bei 1.0.0; der interne Android-Versionscode steigt auf 39. Bei unveränderter App-ID und identischem Signaturschlüssel bleiben Einstellungen, Profilbild und Registrierung erhalten.
4. Überwachung und Diagnose prüfen. In ioBroker Änderungen der Datenpunktpfade, Aliase, Automationen und VIS-Verknüpfungen berücksichtigen: aus `geocheck.0.residents.<Bewohner>` wird `iodaho.0.residents.<Bewohner>`. Bestehende Datenpunkte werden nicht automatisch umgebogen.
5. Alte Instanz bis zum erfolgreichen Test deaktiviert behalten. Auf keinen Fall beide Instanzen gleichzeitig mit demselben Empfangsbot betreiben.

## 6. Hilfe bei Problemen

- **Kein QR für Bot-Erstellung:** Adapter mindestens in der aktuellen Version V1.0.0 verwenden. Browser aktualisieren und den Bewohnerdialog erneut öffnen.
- **Telegram öffnet sich erst im Browser:** Link kopieren und innerhalb von Telegram unter Gespeicherte Nachrichten öffnen. Bei längerem Laden den Bewohnerstatus in ioBroker prüfen; ist der Bot erkannt, direkt mit dem ioDaho-QR fortfahren.
- **Sendebot nicht erkannt:** Einstellungen testen, vorgeschlagenen Namen und Administrator-ID prüfen, ggf. den separaten Sendebot-Token im Adapter manuell zuordnen.
- **Neuregistrierung erforderlich:** Alter Bewohner ist deaktiviert. Neue Einladung und persönlichen QR-Code aus dem Adapter verwenden.
- **Telegram 409:** Andere Abfrageinstanz oder Webhook für denselben Bot stoppen.
- **Verbindungstest ohne Rückantwort:** Bot-zu-Bot-Modus für beide Bots, aktuelle Versionen, Internet, richtige Einladung und Freigabe prüfen. Bei abgelaufener Einladung neu registrieren.
- **UNKNOWN:** GPS-Genauigkeit, Hintergrundaktivität, WLAN-Berechtigungen, Internet und letzte Meldung in Diagnose prüfen.
- **APK installiert sich nicht:** Die APK muss mit demselben dauerhaften Signaturschlüssel signiert sein; der interne Android-Versionscode muss steigen. Nicht vorschnell deinstallieren.
- **Gerät verloren:** Bewohner im Adapter sperren oder widerrufen. Verwaltete Bot-Tokens werden beim Widerruf nach Möglichkeit bei Telegram erneuert; manuell zugeordnete Token zusätzlich in BotFather widerrufen.

## Lizenz und Quellcode

**Copyright © 2026 peoples0815.** Der eigene ioDaho-App-Quellcode steht unter der **GNU General Public License Version 3 (GPL-3.0-only)**. Private und kommerzielle Nutzung, Änderungen und Weitergabe sind nach Maßgabe der GPL zulässig. Bei Weitergabe GPL-pflichtiger abgeleiteter Versionen bleiben die Lizenz- und Urheberrechtshinweise erhalten und der entsprechende Quellcode muss gemäß GPL bereitgestellt werden.

- [Vollständiger Lizenztext](LICENSE)
- [Zusätzliche Erlaubnis für Google-Play-Dienste](LICENSE-EXCEPTION)
- [Drittanbieterhinweise](THIRD_PARTY_NOTICES.md)
- [Quellcode und Build-Anleitung](SOURCE.md)

ioDaho selbst ist ein kostenloses, unabhängiges Open-Source-Projekt. Die Google-Play-Dienste und andere Drittanbieterkomponenten behalten ihre eigenen Bedingungen. Die App zeigt den Projektlizenztext und die mitgelieferten Lizenzhinweise unter **⋮ → Über ioDaho → Lizenzbedingungen** auch offline an. Die sicherheitsbezogenen Nutzungshinweise und gesetzlichen Gewährleistungsregeln bleiben unberührt.

## Datenschutz

Anwesenheitsmeldungen und Profilbild werden mit individuellem AES-256-GCM-Schlüssel verschlüsselt. Telegram kennt dennoch Verbindungs- und Nachrichtenmetadaten. QR-Code und Sendebot-Token vertraulich behandeln. Das Smartphone speichert seinen Token verschlüsselt im Android-Keystore-Kontext. Der Adapter prüft den Botsender, die Registrierung, Nachrichtenintegrität und Zeitstempel. Zugriff auf den ioBroker-Adapter, Datenpunkte und den Rechner entsprechend beschränken.

## Versionshistorie und Kompatibilität

| Android-App | ioBroker-Adapter | Veröffentlichung |
|---|---|---|
| **1.0.0** | **1.0.x** | **First Release** – erste öffentliche ioDaho-Version. Anwesenheit per GPS und optional Heim-WLAN, persönliche Sendebots, verschlüsselte Statusmeldungen und Profilbilder, QR-Einrichtung, App-Schutz, Diagnose, Benachrichtigungen, 48-Stunden-Historie in App und Adapter, VIS-Karten und Updateprüfung. |

Die vorherigen Entwicklungsstände sind keine öffentlichen ioDaho-Releases. Bereits bestätigte GeoCheck-Sendebot-Verbindungen der Reihe 0.2.x werden während des Umstiegs weiter akzeptiert, damit die Einrichtung erhalten bleibt. Für neue Installationen ist ioDaho 1.0.x vorgesehen.
