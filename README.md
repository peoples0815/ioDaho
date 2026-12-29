<h1><img src="./iodaho-logo.png" width="72" height="72" align="left" alt="ioDaho-Logo" /> ioDaho<br /><sub>Android-App</sub></h1>

**Anwesenheitserkennung für dein smartes „Dahoam“**

![Android](https://img.shields.io/badge/Android-0.1.0-3579b5)
![Adapter](https://img.shields.io/badge/Adapter-0.1.0-3579b5)
[![Lizenz](https://img.shields.io/badge/Lizenz-GPL--3.0-e2a123)](LICENSE)

**Android V0.1.0** · Versionsstand: 29.12.2026 · interner Versionscode 46

[**Aktuelle Android-APK herunterladen**](https://github.com/peoples0815/ioDaho/releases/latest/download/ioDaho.apk) · [Versionshinweise](https://github.com/peoples0815/ioDaho/releases/latest)

> **Einmalige Neuinstallation für die neue Versionsreihe:** Die endgültige Android-App-ID lautet `de.iodaho`. Nur Installationen mit der früheren App-ID `de.presencecheck.v2` können nicht direkt durch diese APK aktualisiert werden. Bereits installierte ioDaho-Versionen mit der neuen App-ID `de.iodaho` und gleicher Signatur können ohne Neuregistrierung aktualisiert werden. Nur beim Wechsel der App-ID die bisherige Überwachung stoppen und die alte App deinstallieren. Bestehende Bewohner im Adapter über „Neu registrieren“ neu verbinden, nicht löschen. Die lokale App-Historie und die App-Einstellungen werden nicht übernommen; die Adapter-Historie bleibt bei der Neuregistrierung erhalten.

Entwickler: **peoples**  
Entwicklungsunterstützung: OpenAI ChatGPT

> [!WARNING]
> **Nur für Komfortautomationen!** ioDaho ist nicht für Alarmanlagen, Zutrittssteuerung, Personenschutz oder andere sicherheitskritische Zwecke geeignet. Standort, Netzverbindung und Android-Hintergrundbetrieb können ausfallen. UNKNOWN ist weder ein Beweis für Anwesenheit noch für Abwesenheit.

## Was ist ioDaho?

ioDaho ermittelt auf dem Smartphone, ob sich ein Bewohner zu Hause, in der Nähe, auf dem Heimweg oder außerhalb der konfigurierten Zonen befindet. GPS und optional Heim-WLAN werden lokal ausgewertet. Für die Anwesenheit werden nur Status, Zeit und Erkennungsquelle verschlüsselt an ioBroker übertragen – keine laufenden GPS-Koordinaten. Ein kleines Profilbild wird ebenfalls verschlüsselt synchronisiert.

Der Versand läuft über die Telegram Bot API. Jedes Smartphone hat einen eigenen Sendebot; der Haushalt hat einen Empfangsbot. Der Empfangsbot wird ausschließlich vom ioDaho-Adapter abgefragt. Für die App wird **kein persönliches Telegram-Konto**, keine Telegram-App auf dem Smartphone und kein Telegram-Anmeldecode benötigt. Der Administrator benötigt für die Bot-Erstellung ein nach den Telegram-Regeln zulässiges Konto. Kein MQTT, kein öffentlicher ioBroker-Port, kein zusätzlicher Telegram-Adapter.

## Voraussetzungen

> [!IMPORTANT]
> **Kompatibilität:** Android V0.1.0 und ioBroker-Adapter V0.1.x verwenden persönliche Sendebots.

| Voraussetzung | Administrator | Bewohner |
|---|---|---|
| Telegram-Konto und aktuelle Telegram-App zur Bot-Erstellung | Ja | Nein |
| API-ID, API-Hash, Telefonnummer oder Telegram-Anmeldecode in ioDaho | Nein | Nein |
| Persönlicher Sendebot, verwaltet durch den Adapter | Richtet ihn ein | Wird per QR-Code übernommen |
| ioDaho-App V0.1.0 | Falls selbst Bewohner | Ja |

- Android 8 oder neuer (mit Google Play-Diensten für die Standortermittlung).
- Internetzugang auf Smartphone und ioBroker, Standortberechtigung, bei Heim-WLAN genaue Standortfreigabe und gegebenenfalls Berechtigung für Geräte in der Nähe.
- ioBroker mit aktuellem Admin (mind. 7.8.20), js-controller ab 5, Node.js ab 20 und **ioDaho-Adapter V0.1.x**.
- Ein eigener Telegram-Empfangsbot, dessen Token nur im Adapter gespeichert wird. Nicht gleichzeitig mit einem anderen Adapter oder Webhook verwenden.
- Bewohner müssen über die Standortauswertung und den Zweck informiert sein.

## 1. Empfangsbot einmalig einrichten

1. Im Telegram-Konto des Administrators [@BotFather](https://t.me/BotFather) öffnen und `/newbot` eingeben.
2. Anzeigename und freien Benutzernamen vergeben, der auf `bot` endet.
3. Bot-Token kopieren und ausschließlich in ioBroker eintragen. Niemals in GitHub, Nachrichten oder Screenshots veröffentlichen.
4. [ioDaho-Adapter](https://github.com/peoples0815/ioBroker.iodaho) installieren bzw. aktualisieren, unter **Instanzen → iodaho.0 → Einstellungen** den Token eintragen. Empfangsbot in Telegram einmal mit **Start** öffnen und `/id` senden. Die zurückgemeldete eigene Telegram-ID des Administrators in ioBroker eintragen. Ohne ID bleibt die QR-Alternative.
5. Heimatposition in den allgemeinen ioBroker-Systemeinstellungen hinterlegen. Entfernungsradien und optional Heim-WLAN-SSIDs im Adapter konfigurieren.
6. Speichern und Adapter starten. **Gespeicherte Einstellungen testen** wählen. Der Adapter aktiviert Bot-zu-Bot-Kommunikation und Bot-Verwaltung über die offizielle Bot API.

Die verwendeten Telegram-Funktionen sind unter [Telegram-Bots](https://core.telegram.org/bots/features) und [Bot API](https://core.telegram.org/bots/api) dokumentiert. Die Bot-Erstellung wurde im praktischen Einsatz ausprobiert; prüfe trotzdem mit einem Testbewohner, ob der anschließende Verbindungstest und die Anwesenheitsübertragung in deinem Haushalt zuverlässig funktionieren.

## 2. Bewohner und Sendebot anlegen

### Schritt A: Sendebot erstellen (Administrator)

1. Im Adapter den Tab **Bewohner** öffnen, **Bewohner hinzufügen** anklicken, Namen eingeben und **Sendebot vorbereiten** wählen.
2. Bei hinterlegter Administrator-ID erscheint im privaten Telegram-Chat des Empfangsbots eine Schaltfläche **Sendebot erstellen – Name**. Anklicken und die Erstellung in Telegram bestätigen. Den vorgeschlagenen Bot-Benutzernamen nicht ändern.
3. Der Adapter übernimmt den Sendebot-Token automatisch. Während des geöffneten Dialogs wird der Fortschritt alle fünf Sekunden aktualisiert. Ist die Übernahme abgeschlossen, erscheint die Einrichtungs-QR-Freigabe im Adapter und eine Telegram-Bestätigung.
4. Bei fehlender Zustellung: Telegram-ID prüfen, im Empfangsbot Start drücken und nach mindestens 30 Sekunden erneut senden. Unter **Alternative: QR-Code / Link** steht eine alternative Einrichtungsmöglichkeit zur Verfügung: mit der normalen Kamera des Administrator-Smartphones scannen bzw. Link in Telegram öffnen.
5. Bei fehlgeschlagener Übernahme eines bereits erkannten Bots **Übernahme erneut versuchen** wählen, statt einen neuen Bot zu erstellen. Wie schnell Telegram den eigenen Erstellungsdialog lädt, kann der Adapter nicht beeinflussen.

### Schritt B: Einrichtungs-QR anzeigen (Administrator)

1. Nach der erfolgreichen Bot-Erstellung **ioDaho-QR anzeigen** im Dialog wählen. Alternativ über das Drei-Punkte-Menü des Bewohners **QR anzeigen** wählen.
2. Diesen persönlichen QR-Code direkt dem vorgesehenen Bewohner zeigen. Er enthält den Sendebot-Token, die individuellen Verschlüsselungsdaten und die Haushaltseinstellungen. Die Einladung ist 15 Minuten gültig und nur einmal zur Registrierung verwendbar.
3. Falls die verwaltete Bot-Erstellung nicht klappt: in BotFather einen separaten Sendebot anlegen und über **Sendebot-Token zuordnen** diesem Bewohner zuweisen. Nicht den Empfangsbot-Token verwenden.

> [!IMPORTANT]
> **Normalerweise nur ein QR-Code:** Der Administrator erstellt den Bot direkt im Telegram-Chat. Der persönliche ioDaho-QR wird anschließend in der App des Bewohners gescannt. Nur wenn die QR-/Link-Alternative zur Bot-Erstellung benutzt wird, gibt es zwei unterschiedliche QR-Codes. Beide nicht veröffentlichen; der persönliche QR enthält vertrauliche Zugangsdaten.

## 3. App auf dem Smartphone einrichten

1. Die aktuelle signierte ioDaho-APK aus einer vertrauenswürdigen Quelle des Projekts beziehen (z. B. aus einer bereitgestellten [GitHub-Veröffentlichung](https://github.com/peoples0815/ioDaho/releases)). Die APK installieren bzw. bei einer bestehenden Installation mit App-ID `de.iodaho` und gleicher Signatur als Update installieren. Android kann eine Bestätigung zur Installation aus dieser Quelle verlangen.
2. Einführung lesen, Sicherheitshinweis bestätigen. Profilbild auswählen: einer von 27 Avataren, Kamera oder Galerie. Bei späteren Updates mit gleicher App-ID kann das bestehende Profilbild weiterverwendet werden.
3. **Mit ioBroker verbinden → QR-Code scannen** wählen, den persönlichen Einrichtungs-QR aus dem Adapter scannen und übernehmen. **Sendebot verbinden** wählen. Die App prüft die Bot-Identität; keine persönlichen Telegram-Daten erforderlich.
4. Heimatposition und Entfernungsradien kontrollieren. Die abgeleitete Adresse dient nur der Orientierung. Für die Adressabfrage können Koordinaten an den Android-Geocoding-Anbieter übermittelt werden. Bei Bedarf Berechtigung für GPS erteilen.
5. Heim-WLAN auswählen, die aus dem QR-Code übernommenen Netzwerke prüfen oder **Nur GPS** auswählen. Die Verschlüsselungsdaten werden bereits aus der Einladung übernommen.
6. Benachrichtigungs- und Standortberechtigungen erteilen sowie zulässige Hintergrundaktivität prüfen. Bei restriktiven Akku-Einstellungen kann die Erkennung unzuverlässig werden.
7. **Verbindung testen**. Der Adapter zeigt die neue Anfrage automatisch in der Bewohnerkarte an. Administrator: **Freigeben** wählen, Sendebot-ID kontrollieren und bestätigen. Die App wartet auf die verschlüsselte Rückantwort von ioBroker. Erst nach gültiger Bestätigung ist die Einrichtung abgeschlossen.
8. **Überwachung starten**. Der Standortdienst läuft im Hintergrund, solange Android dies zulässt.

### Einblicke in die App

Die folgenden ioDaho-Designvorschauen aus der bisherigen Entwicklung zeigen den Einrichtungsablauf, die Anwesenheitsanzeige und die Einstellungen mit fiktiven Beispieldaten. Sie sind aus dem Funktionsumfang abgeleitete Illustrationen, keine Originalaufnahmen eines installierten Geräts. Je nach Android-Version kann die Darstellung abweichen.

![Einrichtung, Profilbild und persönliche QR-Einladung](docs/screenshots/iodaho-einrichtung.png)

![Aktive Überwachung, 48-Stunden-Historie und Diagnose](docs/screenshots/iodaho-ueberwachung.png)

![Drei-Punkte-Menü und Einstellungen](docs/screenshots/iodaho-einstellungen.png)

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

### App-Sicherheit

Die Gerätesperre und das sofortige Sperren beim Ausschalten des Displays werden über Schiebeschalter eingestellt. Die Sperrzeit nach App-Wechsel lässt sich über ein Auswahlmenü festlegen (Standard: 2 Minuten). Der Schalter „Screenshots erlauben“ ist standardmäßig deaktiviert. Bei ausdrücklicher Freigabe sind Bildschirmaufnahmen der entsperrten Hauptansicht und ausgewählter normaler Dialoge möglich. Einrichtung, persönliche QR-Einladungen, Verschlüsselung, Entsperrung und Hintergrundansicht bleiben vom Screenshot-Schutz erfasst. Sicherheitseinstellungen lassen sich nur nach Geräteauthentifizierung ändern.

### Technischer Profilrahmen

Das Profilbild bleibt unverändert; ein dezenter Leuchtring zeigt den technischen Betriebszustand unabhängig von HOME, NEARBY, RETURNING und AWAY. Grün pulsiert bei aktiver Überwachung, gültiger Erkennungsquelle (GPS oder Heim-WLAN) und frischer, passender Telegram-Bestätigung. Gelb pulsiert bei vorübergehender Einschränkung oder Start; Rot steht bei längerer Störung und Grau bei gestoppter Überwachung still. Die Animation läuft in einem fünfsekündigen Zyklus nur auf der sichtbaren Hauptansicht. Eine Bestätigung älter als acht Minuten führt mindestens zu Gelb; nach 15 Minuten ohne Bestätigung oder bei längerem bestätigten technischen Ausfall wird Rot angezeigt. Telegram-Bestätigung ist kein Beweis für die Verarbeitung im Adapter.

Antippen des Profilbildes öffnet die Diagnose. Über „Profilbild ändern“ bleibt die bisherige Bildauswahl erreichbar. Der Hinweis zur verschlüsselten Übertragung und Anzeige des Profilbildes befindet sich in der Auswahl statt dauerhaft in der Hauptansicht.

### Diagnose und Systemprüfung

Die Bereiche Verbindung, Standort, Nachrichtenversand, Dienstlaufzeit sowie Berechtigungen, Akku & Hintergrund, Netzwerk und Gerät lassen sich einzeln aufklappen. Die Systemprüfung liest lokale Android-Einstellungen im geöffneten Diagnosefenster und aktualisiert sie regelmäßig. Grün steht für eine bestätigte Einstellung, Gelb für einen möglichen Problempunkt, Rot für fehlende Voraussetzungen und Grau für Information bzw. nicht prüfbare Zustände.

- **Berechtigungen:** präziser Standort, Standortdienste, Google-Standortdienste und Benachrichtigungskanäle.
- **Akku & Hintergrund:** Akkuoptimierung, Android-Hintergrundbeschränkung, Energiesparmodus, Doze und Low Power Standby (soweit vom Gerät unterstützt). Herstellerspezifische Regeln müssen gegebenenfalls manuell geprüft werden.
- **Netzwerk:** Android-Internetvalidierung, Netztyp, Datensparmodus und die eingerichtete Heim-WLAN-Erkennung.
- **Dienstlaufzeit:** letzter Ausführungszeitpunkt und längste beobachtete Pause zwischen Dienst-Ticks; Versandversuche, Fehlschläge und letzte Telegram-Bestätigung. Diese Werte gelten für den laufenden App-Prozess; Dienstpausen seit dem letzten Start.

Über die jeweiligen Schaltflächen öffnest du die Android-Einstellungen. Die App fordert keine neuen Berechtigungen für die Prüfung an. Ein sichtbar gestarteter Standort-Vordergrunddienst benötigt hier keine separate Freigabe für Standortzugriff „Immer erlauben“. Die Prüfung kann keine herstellerspezifischen Akku-Regeln auslesen und garantiert keinen durchgängigen Betrieb. Wenn Android den Prozess beendet, gehen die flüchtigen Diagnosewerte verloren. Im geöffneten Fenster ist Doze üblicherweise nicht aktiv; Dienstpausen können zuvor stattgefunden haben.

Die Benachrichtigungen sind in Verbindungsstatus und Anwesenheitsstatus gruppiert; Auswahl und Speicherung ändern sich nicht.

### Updates der App

ioDaho prüft bei laufender App oder aktiver Überwachung höchstens alle drei Tage, ob auf [GitHub Releases](https://github.com/peoples0815/ioDaho/releases/latest) eine neuere offizielle Version mit APK veröffentlicht wurde. Entwürfe und Vorabversionen werden nicht angeboten. Bei einer vollständig beendeten App findet keine eigenständige Hintergrundprüfung statt.

- Ein schmaler Hinweis erscheint oben in der App. Bei erlaubten Android-Benachrichtigungen kann zusätzlich eine Update-Benachrichtigung erscheinen.
- **Änderungen** klappt die Versionshinweise auf. **Später** unterdrückt weitere automatische Hinweise zu dieser Version.
- Über **⋮ → Auf Updates prüfen** kannst du jederzeit manuell prüfen, auch nach „Später“.
- **Herunterladen** öffnet die offizielle APK im Browser. Android übernimmt die Installation nach deiner Bestätigung. Bei gleicher App-ID und unverändertem Signaturschlüssel bleiben die Einstellungen und Registrierung erhalten. Die Erlaubnis zur Installation aus dieser Quelle kann erforderlich sein; Play Protect sollte aktiviert bleiben. Prüfe danach, ob die Überwachung aktiv ist.

Die App prüft ausschließlich offizielle Releases der neuen Versionsreihe (Release-Tags mit dem Präfix `iodaho-v`). Ältere Veröffentlichungen der vorherigen Reihe und private Testversionen werden nicht als Updates angeboten.

![Update-Hinweis und geschützter App-Zugriff (Beispieldarstellung)](docs/screenshots/iodaho-updates-sicherheit.png)

### Datenpunkte, Historie und Visualisierung

Unter `iodaho.0.residents.<Bewohner>`:
- `status` (HOME, NEARBY, RETURNING, AWAY, UNKNOWN)
- `available` (true nur bei HOME)
- `last_seen` (Zeit der letzten gültigen Meldung)
- `source` (GPS, WIFI, BOTH, NONE)
- `history` (rollierende 48-h-Statushistorie in JSON)

Die Bewohnerkarte in ioBroker zeigt den Status, die letzte Meldung, das Profilbild sowie den Verlauf. Für VIS-1 und VIS-2 kann die ioDaho-Bewohnerkarte aus den Webkomponenten verwendet werden, sofern die VIS-Version sie unterstützt. Den jeweiligen Historien-Datenpunkt auswählen. Für Details siehe [Adapter](https://github.com/peoples0815/ioBroker.iodaho).

## 5. Hilfe bei Problemen

- **Kein QR für Bot-Erstellung:** Telegram-ID des Administrators prüfen. Den Bewohnerdialog erneut öffnen und bei Bedarf **Alternative: QR-Code / Link** ausklappen.
- **Telegram öffnet sich erst im Browser:** Link kopieren und innerhalb von Telegram unter Gespeicherte Nachrichten öffnen. Bei längerem Laden den Bewohnerstatus in ioBroker prüfen; ist der Bot erkannt, direkt mit dem ioDaho-QR fortfahren.
- **Sendebot nicht erkannt:** Einstellungen testen, vorgeschlagenen Namen und Administrator-ID prüfen, ggf. den separaten Sendebot-Token im Adapter manuell zuordnen.
- **Einladung abgelaufen oder Registrierung widerrufen:** Neue Einladung im Adapter erstellen und persönlichen QR-Code in der App scannen.
- **Telegram 409:** Andere Abfrageinstanz oder Webhook für denselben Bot stoppen.
- **Verbindungstest ohne Rückantwort:** Bot-zu-Bot-Modus für beide Bots, aktuelle Versionen, Internet, richtige Einladung und Freigabe prüfen. Bei abgelaufener Einladung neu registrieren.
- **UNKNOWN:** GPS-Genauigkeit, Hintergrundaktivität, WLAN-Berechtigungen, Internet und letzte Meldung in Diagnose prüfen.
- **APK installiert sich nicht:** Die APK muss mit demselben dauerhaften Signaturschlüssel signiert sein; der interne Android-Versionscode muss steigen. Nicht vorschnell deinstallieren. Die einzige Ausnahme ist der ausdrücklich angekündigte einmalige Wechsel auf die App-ID `de.iodaho`.
- **Gerät verloren:** Bewohner im Adapter sperren oder widerrufen. Verwaltete Bot-Tokens werden beim Widerruf nach Möglichkeit bei Telegram erneuert; manuell zugeordnete Token zusätzlich in BotFather widerrufen.

## 6. Über dieses Projekt

ioDaho ist ein privates, nicht kommerzielles Open-Source-Projekt, das der ioBroker-Community kostenlos zur Verfügung gestellt wird. Die App wird direkt über GitHub bereitgestellt; eine Veröffentlichung im Google Play Store ist nicht vorgesehen.

Die Idee, Konzeption, Gestaltung und Erprobung erfolgen durch den Projektentwickler. Die Programmierung und Dokumentation entstanden mit Unterstützung künstlicher Intelligenz (OpenAI ChatGPT).

Die Entwicklung erfolgt in der Freizeit. Es besteht kein Anspruch auf Support, Fehlerbehebungen, Aktualisierungen oder eine dauerhafte Weiterentwicklung. Anregungen und konstruktives Feedback aus der Community sind willkommen. Die gesetzlichen Bestimmungen und die Lizenzbedingungen bleiben unberührt.

## 7. Lizenz und Quellcode

**Copyright © 2026 peoples0815.** Der eigene ioDaho-App-Quellcode steht unter der **GNU General Public License Version 3 (GPL-3.0-only)**. Private und kommerzielle Nutzung, Änderungen und Weitergabe sind nach Maßgabe der GPL zulässig. Bei Weitergabe GPL-pflichtiger abgeleiteter Versionen bleiben die Lizenz- und Urheberrechtshinweise erhalten und der entsprechende Quellcode muss gemäß GPL bereitgestellt werden.

- [Vollständiger Lizenztext](LICENSE)
- [Zusätzliche Erlaubnis für Google-Play-Dienste](LICENSE-EXCEPTION)
- [Drittanbieterhinweise](THIRD_PARTY_NOTICES.md)
- [Quellcode und Build-Anleitung](SOURCE.md)

ioDaho selbst ist ein kostenloses, unabhängiges Open-Source-Projekt. Die Google-Play-Dienste und andere Drittanbieterkomponenten behalten ihre eigenen Bedingungen. Die App zeigt den Projektlizenztext und die mitgelieferten Lizenzhinweise unter **⋮ → Über ioDaho → Lizenzbedingungen** auch offline an. Die sicherheitsbezogenen Nutzungshinweise und gesetzlichen Gewährleistungsregeln bleiben unberührt.

## 8. Datenschutz

Anwesenheitsmeldungen und Profilbild werden mit individuellem AES-256-GCM-Schlüssel verschlüsselt. Telegram kennt dennoch Verbindungs- und Nachrichtenmetadaten. QR-Code und Sendebot-Token vertraulich behandeln. Das Smartphone speichert seinen Token verschlüsselt im Android-Keystore-Kontext. Der Adapter prüft den Botsender, die Registrierung, Nachrichtenintegrität und Zeitstempel. Zugriff auf den ioBroker-Adapter, Datenpunkte und den Rechner entsprechend beschränken.

## 9. Gewährleistung und Haftung / Disclaimer

ioDaho ist ein kostenloses Open-Source-Freizeitprojekt.

Die Software wird im vorhandenen Zustand („as is“) und ohne
ausdrückliche oder stillschweigende Garantien bereitgestellt.
Eine fehlerfreie Funktion, dauerhafte Verfügbarkeit oder Eignung
für einen bestimmten Anwendungszweck wird nicht zugesichert.

Die Nutzung erfolgt eigenverantwortlich. Für Gewährleistung
und Haftung gelten die Bestimmungen der GNU General Public
License Version 3 (GPL-3.0), insbesondere die Abschnitte 15 bis 17.

ioDaho ist ausschließlich für Komfortautomationen vorgesehen
und nicht für Alarmanlagen, Zutrittssteuerungen, Personenschutz
oder andere sicherheitsrelevante Anwendungen geeignet.

Es besteht kein Anspruch auf Support, Fehlerbehebungen,
Aktualisierungen oder eine dauerhafte Weiterentwicklung.

## 10. Versionshistorie und Kompatibilität

| Android-App | Versionsstand | ioBroker-Adapter | Änderungen |
|---|---|---|---|
| **0.1.0** | **29.12.2026** | **0.1.x** | **First Release der neuen Versionsreihe** – neue App-ID, lokale Systemprüfung und ausklappbare Diagnose, technischer Profilrahmen, 27 Avatare, App-Sicherheit mit Schiebeschaltern und optionaler Screenshot-Freigabe, 48-Stunden-Anwesenheitsverlauf, offizielle Updateprüfung. |
| **Vorversionen** | bis 29.12.2026 | – | Bisherige Entwicklungs-, Test- und Veröffentlichungshistorie. |

Die Versionsdaten sind Erstellungsstände; den tatsächlichen Veröffentlichungszeitpunkt zeigt die jeweilige [GitHub-Veröffentlichung](https://github.com/peoples0815/ioDaho/releases).

[ioDaho für ioBroker](https://github.com/peoples0815/ioBroker.iodaho)
