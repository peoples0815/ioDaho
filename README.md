# GeoCheck

**Dein Standort. Dein Smart Home.**

> [!WARNING]
> **NUR FÜR KOMFORTAUTOMATIONEN – NICHT FÜR SICHERHEITSRELEVANTE ANWENDUNGEN!**
>
> GeoCheck darf nicht für Alarmanlagen, Zutrittskontrollen, Personenschutz, Notrufsysteme oder andere sicherheitskritische Steuerungen verwendet werden.
>
> GPS, WLAN, Telegram und ioBroker können ausfallen oder verzögerte bzw. ungenaue Meldungen liefern. **UNKNOWN (unbekannt) bedeutet nicht, dass eine Person abwesend ist.**

GeoCheck ist eine Android-App zur Anwesenheitserkennung in Verbindung mit ioBroker. Sie erkennt, ob du zu Hause, in der Nähe, auf dem Heimweg oder abwesend bist. GPS und Heim-WLAN werden auf deinem Smartphone ausgewertet. Das ermittelte Ergebnis wird verschlüsselt über Telegram an den GeoCheck-Adapter übertragen.

| | |
| --- | --- |
| Android-App | **V2.0.4 (Testversion)** |
| Empfohlener ioBroker-Adapter | **V0.1.8** (Profilbilder, 48-h-Historie und VIS-Karten) |
| Betriebssystem | Android 8 oder neuer mit Google Play-Diensten |
| Nachrichtenübertragung | Telegram-Direktchat mit einem Bot |
| Verschlüsselung | AES-256-GCM mit individuellem Bewohner-Schlüssel |
| Entwickler | peoples0815 |

Du benötigst keinen MQTT-Broker, keine Portweiterleitung zu ioBroker und kein separates Anwesenheits-Script.



## Inhaltsverzeichnis

- [1. Funktionsweise](#1-funktionsweise)
- [2. Voraussetzungen und Download](#2-voraussetzungen-und-download)
- [3. Telegram einmalig einrichten](#3-telegram-einmalig-einrichten)
- [4. ioBroker einrichten](#4-iobroker-einrichten)
- [5. Smartphone einrichten](#5-smartphone-einrichten)
- [6. GeoCheck im Alltag](#6-geocheck-im-alltag)
- [7. Drei-Punkte-Menü](#7-drei-punkte-menü)
- [8. Datenpunkte und Automationen](#8-datenpunkte-und-automationen)
- [9. Bewohner verwalten](#9-bewohner-verwalten)
- [10. Datenschutz und App-Sicherheit](#10-datenschutz-und-app-sicherheit)
- [11. Hilfe bei Problemen](#11-hilfe-bei-problemen)
- [12. Versionshistorie und Kompatibilität](#12-versionshistorie-und-kompatibilität)

## 1. Funktionsweise

GeoCheck ermittelt auf dem Smartphone die Entfernung und Bewegungsrichtung zum Heimatort und prüft, ob das Gerät mit einem hinterlegten Heim-WLAN verbunden ist. Das Ergebnis wird über die persönliche Telegram-Sitzung an den eingerichteten Bot gesendet. Der ioBroker-Adapter empfängt die Nachricht, prüft den persönlichen Schlüssel und die zuvor freigegebene Telegram-ID und aktualisiert die Datenpunkte des Bewohners.

```mermaid
flowchart LR
 A["Android: GPS und WLAN"] --> B["GeoCheck: Status ermitteln"]
 B --> C["Telegram: AES-256-GCM"]
 C --> D["ioBroker: GeoCheck-Adapter"]
 D --> E["Anwesenheitsdatenpunkte"]
 D -. "Einmaliger Verbindungstest" .-> C
 C -. "Verschlüsselte Antwort" .-> B
```

| Status | Bedeutung |
| --- | --- |
| 🟢 **HOME – Zu Hause** | Innerhalb des Heimradius oder mit einem erkannten Heim-WLAN verbunden, soweit die GPS-Auswertung nicht eindeutig widerspricht. |
| 🔵 **NEARBY – In der Nähe** | Innerhalb des eingestellten Nahradius, außerhalb der Heimatzone. |
| 🔵 **RETURNING – Auf dem Heimweg** | Innerhalb des äußeren Radius und erkennbare Annäherung an die Heimatposition. |
| 🔴 **AWAY – Abwesend** | Eine hinreichend eindeutige GPS-Messung ergibt Abwesenheit; keine Zuordnung zu HOME, NEARBY oder RETURNING. |
| 🟠 **UNKNOWN – Unbekannt** | Keine ausreichend aktuelle oder genaue Messung, widersprüchliche Quellen oder abgelaufene letzte Meldung. |

WLAN ist eine zusätzliche positive Anwesenheitsquelle. Wenn das Smartphone nicht mit dem Heimnetz verbunden ist, kann GPS weiterhin HOME erkennen. Ein WLAN-Verlust allein führt nicht automatisch zu AWAY. Eine geänderte IP-Adresse ist für die App unerheblich. Ein gleichnamiges fremdes WLAN ist allerdings kein sicherer Identitätsnachweis.

Die App überträgt im Normalbetrieb **keine laufenden GPS-Koordinaten**. Sie sendet den Status, die Personenkennung, den Messzeitpunkt und die Erkennungsquelle. ioBroker muss aus dem Internet nicht erreichbar sein; beide Seiten benötigen ausgehenden Internetzugang zu Telegram.

## 2. Voraussetzungen und Download

### Für jeden Bewohner

- Android 8 (API 26) oder neuer mit Google Play-Diensten.
- Eigenes Telegram-Konto mit Zugriff auf Anmeldecode und gegebenenfalls Zwei-Faktor-Passwort. In der EU ist Telegram laut [Nutzungsbedingungen](https://telegram.org/tos) erst ab 18 Jahren zulässig.
- Internetzugang, präzise Standortberechtigung und aktivierter Standortdienst.
- Persönlicher, gültiger QR-Code aus dem GeoCheck-Adapter.

### Einmal pro Haushalt

- ioBroker mit Node.js 20 oder neuer, js-controller 5 oder neuer und Admin 7.8.20 oder neuer.
- Ein dedizierter Telegram-Bot.
- Telegram API-ID und API-Hash.
- [GeoCheck-Adapter V0.1.8](https://github.com/peoples0815/ioBroker.geocheck).
- Heimatkoordinaten, drei Entfernungsradien und optional Heim-WLAN-Namen.

Der bisherige Telegram-Adapter und das PresenceCheck-JavaScript werden für den neuen GeoCheck-Adapter nicht benötigt.

### Android-App herunterladen und installieren

1. Öffne [Releases](https://github.com/peoples0815/GeoCheck/releases) und wähle, sofern veröffentlicht, die passende App-Version.
2. Lade die installierbare Datei **GeoCheck-V2.0.4.apk** herunter. Ein ZIP mit Quellcode ist keine installierbare APK.
3. Öffne die APK auf dem Smartphone. Android kann dich bitten, die Installation aus dieser vertrauenswürdigen Quelle zuzulassen. Nur eine vom Projekt bereitgestellte APK installieren.
4. Öffne **GeoCheck**.

Die App der Version 2.x wird getrennt von der bisherigen V1-App installiert. Stoppe deren laufende Überwachung vor der Neueinrichtung. Bei einem regulären Update innerhalb der Version 2.x mit gleicher APK-Signatur bleiben die Einstellungen bestehen. Installiere die neue APK direkt über die vorhandene App; deinstalliere sie vorher nicht. APKs mit einer anderen Signatur (z. B. frühere Debug-Builds) sind nicht als direktes Update installierbar.

## 3. Telegram einmalig einrichten

Die folgenden Schritte sind nur für den Administrator des Haushalts erforderlich. Die einzelnen Bewohner melden sich später mit ihrem eigenen Telegram-Konto an.

### 3.1 Bot erstellen

1. Öffne den offiziellen Telegram-Client.
2. Suche den offiziellen [@BotFather](https://t.me/BotFather).
3. Sende den Befehl `/newbot`.
4. Vergib einen Anzeigenamen, beispielsweise **GeoCheck**.
5. Lege einen eindeutigen Bot-Benutzernamen mit der Endung `bot` fest, beispielsweise `@DeinGeoBot` (sofern verfügbar).
6. Kopiere den erhaltenen **Bot-Token**. Dieser wird ausschließlich im GeoCheck-Adapter eingetragen.

Der Bot muss nicht einer Gruppe oder einem Kanal hinzugefügt werden. Der Direktchat reicht aus. Teile den Bot-Token niemals per Screenshot oder GitHub. Wenn ein Token offengelegt wurde, muss er beim BotFather widerrufen/erneuert werden.

### 3.2 Telegram API-ID und API-Hash beziehen

1. Öffne [my.telegram.org](https://my.telegram.org/) im Browser.
2. Melde dich mit deiner Telegram-Telefonnummer an.
3. Bestätige den Anmeldecode im offiziellen Telegram-Client.
4. Öffne **API development tools**.
5. Erstelle bei Bedarf eine Anwendung, zum Beispiel mit dem Namen GeoCheck, Short name GeoCheckApp und Plattform Android.
6. Übernimm die numerische **api_id** und den **api_hash** in die Einstellungen des GeoCheck-Adapters.

Diese Werte werden später aus dem QR-Code übernommen. Bewohner müssen API-ID und API-Hash daher in der Android-App nicht manuell eingeben. Sie benötigen trotzdem ihr eigenes Telegram-Konto.

| Zugangsdaten | Verwendung |
| --- | --- |
| Bot-Token | Ausschließlich im ioBroker-Adapter |
| Botname | Per QR-Code in die App |
| API-ID und API-Hash | Im Adapter; persönliche App-Anmeldung über QR-Übernahme |
| Persönliche Telefonnummer, Telegram-Code, ggf. Telegram-Passwort | Nur bei der persönlichen Anmeldung in der App |
| Individueller Nachrichtenschlüssel | Automatisch aus der persönlichen Einladung; keine manuelle Eingabe |

## 4. ioBroker einrichten

### 4.1 Adapter installieren

Der neue Adapter ist zunächst eine Testversion und noch nicht im offiziellen Adapterkatalog enthalten.

1. Öffne den Bereich **Adapter** im ioBroker-Admin.
2. Wähle die Installation aus einer eigenen URL. Je nach Admin-Version befindet sie sich in der erweiterten Adapteransicht.
3. Trage die Repository-URL ein: `https://github.com/peoples0815/ioBroker.geocheck`. Das setzt voraus, dass die Repository zugänglich ist.
4. Füge bei Bedarf eine Instanz unter **Instanzen** hinzu.
5. Öffne die Konfiguration dieser Instanz.

Verwende nicht gleichzeitig denselben Bot in GeoCheck und einer anderen Telegram-Instanz. Falls du die bisherige GeoCheck-Installation weiter testen möchtest, verwende einen separaten Bot. Sonstige Telegram-Instanzen mit anderen Bots können weiterlaufen.

Die vollständige Adapterdokumentation befindet sich in der [Adapter-Repository](https://github.com/peoples0815/ioBroker.geocheck).

### 4.2 Telegram und Haushalt konfigurieren

Im Reiter **Einstellungen** trägst du ein:

| Einstellung | Beispiel / Erklärung |
| --- | --- |
| Bot-Token | Token von BotFather |
| Telegram API-ID | Zahl aus my.telegram.org |
| Telegram API-Hash | API-Hash aus my.telegram.org |
| Heimatposition | Wird aus den ioBroker-Systemeinstellungen übernommen; dort Breitengrad und Längengrad prüfen. |
| Radius für Zu Hause | 150 m (Standard) |
| Radius für In der Nähe | 1.000 m (Standard) |
| Radius für Heimweg | 10.000 m (Standard) |
| Heimnetzwerke | Optional eine SSID pro Zeile, ohne WLAN-Passwort |
| Statusablauf | 900 Sekunden (Standard) |

Die Radien müssen aufsteigend sein; der Heimradius beträgt mindestens 100 m, äußerer Radius höchstens 100.000 m. Die Beispielradien sind keine garantierten Empfehlungen für jedes Grundstück.

Speichere die Einstellungen, starte den Adapter und prüfe **Gespeicherte Einstellungen testen**. Der Datenpunkt `geocheck.0.info.connection` zeigt nach erfolgreicher Telegram-Verbindung `true`.

### 4.3 Persönliche Einladung erstellen

1. Öffne im Adapter den Reiter **Bewohner**.
2. Klicke **Bewohner hinzufügen**.
3. Gib einen Namen ein, z. B. `MaxMustermann`. Erlaubt sind 1–48 Zeichen (A–Z/a–z, Ziffern, Unterstriche und Bindestriche).
4. Bestätige den Dialog. Der persönliche QR-Code wird direkt angezeigt.
5. Zeige den QR-Code ausschließlich dem betreffenden Bewohner.

**Die Einladung ist 15 Minuten gültig.** In diesem Zeitraum muss der Bewohner den Code übernehmen und seine erste Registrierungsanfrage senden. Eine erfolgreiche Anfrage verbraucht die Einladung; eine ausdrückliche Administratorfreigabe folgt danach. Wenn die Einrichtung zu lange dauert, erstelle eine neue Einladung.

## 5. Smartphone einrichten

![Designvorschau: QR-Einrichtung, Profil, Kontodaten und Telegram-Anmeldung](docs/screenshots/geocheck-v2-01-einrichtung.png)

*Designvorschauen der App-Oberfläche (Stand V2.0.0). Die drei Bildtafeln zeigen zwölf Ansichten mit Beispieldaten, keine Originalaufnahmen eines installierten Android-Geräts. Seitdem sind u. a. Freigabehinweise und Profilbild-Diagnose ergänzt worden.*

### 5.1 Einführung und QR-Übernahme

1. Starte die App und lies die Einführung mit der animierten Funktionsübersicht.
2. Bestätige den Sicherheitshinweis über den erforderlichen Haken.
3. Wähle **Mit ioBroker verbinden → QR-Code scannen**.
4. Erlaube den Kamerazugriff für die Aufnahme.
5. Scanne den persönlichen Code aus dem Reiter **Bewohner** des Adapters.
6. Prüfe Name und Bot und bestätige die Übernahme.

Die App übernimmt Name, Botname, API-ID, API-Hash, Heimatkoordinaten, Radien, WLAN-Namen und den individuellen Schlüssel. Die importierten Telegram-API-Daten sind im Assistenten ausgeblendet. In V2 ist eine persönliche Einladung für die Einrichtung erforderlich; alte V1-QR-Codes werden nicht akzeptiert.

### 5.2 Profil erstellen

Wähle Alex, Robin oder ein eigenes Profilbild. Ohne Profilbild kann die Einrichtung nicht abgeschlossen werden. Ab App 2.0.2 und Adapter 0.1.7 wird das Bild nach der Freigabe automatisch als kleines verschlüsseltes JPEG ohne GPS-/EXIF-Metadaten an ioBroker übertragen. Es erscheint in der Bewohnerkarte und in VIS. Das Originalfoto bleibt auf dem Smartphone. Bei der Auswahl eines eigenen Fotos öffnet Android seine Bildauswahl.

### 5.3 Kontodaten und Telegram-Anmeldung

1. Prüfe deinen Namen und den Botnamen. Beide stammen aus der Einladung und sind nicht frei änderbar.
2. Tippe auf **Mit Telegram verbinden**.
3. Gib deine persönliche Telefonnummer ein. Für deutsche Nummern ist `+49` vorbelegt; auch die Eingabe mit führender Null wie `0171 …` wird umgewandelt.
4. Tippe auf **Code anfordern**.
5. Öffne bei Bedarf Telegram über **Telegram öffnen** und lies den Code ab, den Telegram für die Anmeldung bereitstellt.
6. Gib den Code in GeoCheck ein und bestätige ihn. Gib das Telegram-Zwei-Faktor-Passwort nur ein, wenn die Anmeldung danach fragt. Bei besonderen Telegram-Anmeldeverfahren können weitere Bestätigungen erforderlich sein.

Den Anmeldecode nicht an andere Personen weitergeben. Der QR-Code ersetzt nicht die persönliche Telegram-Anmeldung.

### 5.4 Standort und Entfernungseinstellungen

Die Heimatposition wird aus dem Adapter übernommen. Prüfe Breitengrad und Längengrad. Alternativ kannst du **Aktuellen Standort übernehmen** wählen, wenn du dich tatsächlich zu Hause befindest.

GeoCheck kann zur Orientierung automatisch eine Adresse aus den Koordinaten ermitteln. Die Koordinaten sind entscheidend für die Erkennung, nicht der angezeigte Adresstext. Die Adressabfrage nutzt Androids Geocoding-Dienst und kann Koordinaten an dessen Anbieter übermitteln.

Bestätige die drei Radien (HOME, NEARBY, Heimweg). Der Heimwegstatus ist ein zusätzlicher Bewegungszustand und nicht allein vom äußeren Radius abhängig. Ein am äußeren Radius befindliches Gerät, das sich nicht erkennbar annähert, kann AWAY melden.

### 5.5 Heimnetzwerke einrichten

- **Aktuelles WLAN übernehmen** fügt das aktuell verbundene WLAN hinzu.
- **Verfügbare WLANs anzeigen** stößt einen WLAN-Scan an und zeigt die auslesbaren WLAN-Namen. Android kann neue Scans begrenzen; dann werden vorhandene Ergebnisse angezeigt und gekennzeichnet.
- **WLAN hinzufügen** erlaubt die manuelle SSID-Eingabe, falls Android keine Liste liefert.
- **Speichern** übernimmt die Auswahl.
- **Nur GPS – kein WLAN** deaktiviert die zusätzliche WLAN-Erkennung.

Bei beiden WLAN-Schaltflächen fordert GeoCheck den **präzisen Standortzugriff** an, sofern er noch nicht gewährt wurde. Android benötigt diese Berechtigung auch zum Auslesen von WLAN-Namen. Wähle „Genauer Standort“ und „Nur während der Nutzung der App“. Ein bereits gewährter Standortzugriff wird nicht erneut abgefragt. WLAN und die Standortdienste des Geräts müssen eingeschaltet sein. GeoCheck zeigt konkrete Hinweise an, wenn eine Voraussetzung fehlt. Bei verweigerter Berechtigung kann die Freigabe über die App-Einstellungen nachgeholt werden.

Die Heimnetzwerksuche lässt sich nach der Einrichtung über das Drei-Punkte-Menü öffnen, wenn die Überwachung gestoppt ist. Wenn die WLAN-Berechtigung fehlt, wird die WLAN-Erkennung nicht als Abwesenheit gewertet. Der GPS-Status wird davon unabhängig ermittelt. Es gibt keine laufenden WLAN-Scans im Hintergrund.

Das WLAN-Passwort wird nicht abgefragt. Es zählt die tatsächliche aktive Verbindung, nicht das bloße Vorhandensein eines WLANs in der Umgebung.

### 5.6 Berechtigungen bestätigen

| Berechtigung | Zweck |
| --- | --- |
| Kamera | Persönlichen QR-Code scannen |
| Präziser Standort | Entfernungsberechnung und gegebenenfalls WLAN-Erkennung |
| Fotoauswahl | Eigenes Profilbild, sofern gewünscht |
| Benachrichtigungen (Android 13+) | Anzeige des Standortdienstes und optionaler Ereignisse |
| Hintergrund-/Akku-Einstellungen | Zuverlässigere Überwachung bei gesperrtem Display |
| Geräteauthentifizierung | App-Sperre mit sicherer Biometrie, PIN, Muster oder Passwort |

Erlaube den präzisen Standort. Die Überwachung wird als sichtbarer Android-Vordergrunddienst betrieben und kann bei ausgeschaltetem Display weiterlaufen. Lasse GeoCheck nach Möglichkeit ohne Akkuoptimierung arbeiten. Die genauen Menüpunkte unterscheiden sich nach Android-Version und Hersteller.

Es kann trotz korrekter Einstellungen zu Unterbrechungen kommen, etwa durch Energiesparregeln, einen Neustart oder das erzwungene Beenden der App. In diesem Fall App öffnen und Überwachung erneut starten.

### 5.7 ioBroker-Verbindung testen und freigeben

1. Bestätige in der App den Hinweis **Bot-Freigabe**. Tippe danach auf **Verbindung testen**.
2. GeoCheck sendet eine verschlüsselte Registrierungsanfrage. Der Adapter zeigt den Bewohner als **Freigabe ausstehend** an.
3. Öffne in ioBroker **Instanzen → GeoCheck → Bewohner**. Die Registrierungsanfrage erscheint automatisch auf der Bewohnerkarte; ein Neuladen ist normalerweise nicht nötig.
4. Der Administrator verifiziert die angezeigte numerische Telegram-ID gemeinsam mit dem Bewohner und klickt an dessen Eintrag auf **Freigeben**.
5. Die App zeigt die verschlüsselte Empfangsbestätigung an und wartet bis zu fünf Minuten ab Testbeginn auf die Freigabe. Falls die Zeit abläuft, starte den Test erneut.
6. Bei erfolgreicher Prüfung erscheint **Einrichtung abgeschlossen**. Tippe auf **Fertig**.

Die Prüfung verändert den Anwesenheitsstatus nicht. Sie prüft die verschlüsselte Kommunikation und Benutzerfreigabe, nicht die Qualität deines GPS-Empfangs.

### 5.8 Überwachung starten

Nach erfolgreicher Einrichtung wird **Überwachung starten** freigeschaltet. Betätige den grünen Button. Der Hauptbildschirm zeigt die aktuelle Erkennung sowie die Verbindungsanzeigen an.

## 6. GeoCheck im Alltag

![Designvorschau: Hauptbildschirm, Heimatposition, Diagnose und Drei-Punkte-Menü](docs/screenshots/geocheck-v2-02-ueberwachung.png)

- **Profil und Anwesenheitsstatus:** Zeigen den eigenen Bewohnernamen, das Profilbild und den lokal ermittelten Status.
- **Standortüberwachung – aktiv/inaktiv:** Zeigt im Kopfbereich, ob die Überwachung läuft.
- **Heimatposition und Entfernungseinstellungen:** Aufklappbare Bereiche. Änderungen bei gestoppter Überwachung vornehmen.
- **Steuerung:** Start grün, Stopp rot. Der Verbindungstest und die Telegram-Abmeldung sind während aktiver Überwachung gesperrt.
- **Statusanzeigen:** Telegram, Bot, GPS und WLAN signalisieren den jeweiligen Zustand.

Bei gestoppter Überwachung werden keine laufenden Anwesenheitsmeldungen gesendet. Der Adapter setzt einen veralteten Status erst nach Ablauf seines konfigurierten Zeitlimits auf UNKNOWN. Die App kann bei gestoppter Überwachung den verschlüsselten **Verbindungstest** wiederholen, ohne einen Anwesenheitsstatus zu verändern.

Im laufenden Betrieb sendet GeoCheck bei relevanten neuen Status- oder Quelleninformationen sowie in regelmäßigen Abständen eine aktuelle Meldung, sofern verwertbare Messungen vorhanden sind. Ältere oder ungenaue GPS-Messungen und Messunsicherheit an den Radiusgrenzen können zu UNKNOWN führen.

## 7. Drei-Punkte-Menü

![Designvorschau: Benachrichtigungen, Netzwerke, Verschlüsselung und App-Sicherheit](docs/screenshots/geocheck-v2-03-einstellungen.png)

### Diagnose

Die Diagnose zeigt detaillierte Informationen zur Verbindungs- und Standortauswertung:

| Anzeige | Bedeutung |
| --- | --- |
| Telegram / Bot | Verbindungszustand und Erreichbarkeit des Bots |
| GPS | Ob ein gültiger Standortfix vorliegt |
| Heim-WLAN / aktuelles WLAN | Erkennung des hinterlegten Netzes |
| Erkennungsquelle | GPS, WIFI, BOTH oder NONE |
| ioBroker-Einrichtung | Ergebnis des verschlüsselten Verbindungstests und Adapterversion |
| Letzte GPS-Messung | Zeitpunkt der letzten Messung |
| GPS-Genauigkeit / Fix-Alter | Qualität und Aktualität der Messung |
| Entfernung zum Heimatort | Lokal berechnete Entfernung |
| Letzter Sendeversuch | Zeitpunkt und Status des letzten Nachrichtenversands |
| Letzte Telegram-Bestätigung | Zeitpunkt und Status der von Telegram angenommenen Meldung |
| Profilbild | Ob ioBroker die Übertragung des kleinen Profilbildes bestätigt hat |

**Eine Telegram-Bestätigung bedeutet nicht automatisch, dass ioBroker die einzelne Statusmeldung verarbeitet hat.** Für eine vollständige Kommunikationsprüfung verwende den separaten Verbindungstest. Vergleiche bei Bedarf `last_seen` im Adapter. Diagnosewerte beziehen sich auf den laufenden App-Prozess.

### Benachrichtigungen

Optionale Ereignisse lassen sich einzeln an- und abwählen:

- Telegram verbunden/getrennt
- Bot erreichbar/nicht erreichbar
- GPS gültiger Fix/kein gültiger Fix
- Heim-WLAN-Verbindung bzw. Status
- HOME, NEARBY, RETURNING, AWAY und UNKNOWN

Speichere die gewünschten Optionen. Die optionalen Meldungen sind anfangs ausgeschaltet und werden erst nach abgeschlossener Einrichtung und bei späteren relevanten Änderungen ausgelöst. Die Android-Anzeige des laufenden Standortdienstes bleibt davon unabhängig.

### Heimnetzwerksuche

Gespeicherte SSIDs ansehen, weitere Netzwerke hinzufügen, aktuell verbundene WLANs übernehmen oder Heimnetzwerke entfernen. Bei aktiver Überwachung ist die Bearbeitung eingeschränkt. Du kannst ebenfalls auf reine GPS-Auswertung umstellen.

### Nachrichtenverschlüsselung

Hier siehst du, ob bereits ein persönlicher Schlüssel gespeichert ist. Eine manuelle Eingabe oder Anzeige des Schlüssels ist in V2 nicht vorgesehen. Bei einem gewünschten Wechsel wird eine neue Einladung im Adapter erstellt (siehe Abschnitt 9).

### App-Sicherheit

Schütze die App mit der am Gerät verfügbaren sicheren biometrischen Erkennung oder Geräte-PIN, Muster bzw. Passwort. Nach der Einrichtung ist der App-Schutz standardmäßig vorgesehen. Die Karenzzeit nach einem App-Wechsel ist konfigurierbar (Standard zwei Minuten); beim Sperren des Handys kann sofortiger Schutz aktiviert werden. Änderungen erfordern eine Geräteauthentifizierung. Während der Ersteinrichtung wird eine wiederholte Sperre vermieden.

### Weitere Bewohner

Einladungen und individuelle Schlüssel werden ausschließlich im ioBroker-Adapter angelegt. Eine bereits eingerichtete App kann ihren persönlichen QR-Code nicht für einen weiteren Bewohner teilen.

### Über GeoCheck

Hier findest du Entwickler, App-Version, kompatible Adapterversion, Nachrichtenprotokoll sowie die Verweise auf das GitHub-Projekt und die Lizenzinformationen.

## 8. Datenpunkte und Automationen

Der Adapter erzeugt für jeden angelegten Bewohner fünf eigene Datenpunkte. Beispiel für die Instanz `geocheck.0` und den Bewohner `MaxMustermann`:

```text
geocheck.0
├── info
│   └── connection
└── residents
    └── MaxMustermann
        ├── status
        ├── available
        ├── last_seen
        ├── source
        └── history
```

| Datenpunkt | Typ | Inhalt |
| --- | --- | --- |
| `status` | String | HOME, NEARBY, RETURNING, AWAY, UNKNOWN |
| `available` | Boolean | true ausschließlich bei HOME |
| `last_seen` | String | UTC-Zeitpunkt der letzten akzeptierten Statusmeldung |
| `source` | String | GPS, WIFI, BOTH oder NONE |
| `history` | JSON als String | Statuswechsel der letzten 48 Stunden |

Der Wert `info.connection` zeigt, ob die Telegram-Verbindung des Adapters erfolgreich ist. Ohne akzeptierte neue Meldung wechselt der Status nach dem konfigurierten Statusablauf, standardmäßig 900 Sekunden, auf UNKNOWN.

Bereits vorhandene Alias-Datenpunkte können auf die neuen Ziele umgestellt werden. Beispiel:

| Vorhandener Alias | Neues Ziel |
| --- | --- |
| `alias.0.Bewohner.MaxMustermann.AVAILABLE` | `geocheck.0.residents.MaxMustermann.available` |
| `alias.0.Bewohner.MaxMustermann.last_seen` | `geocheck.0.residents.MaxMustermann.last_seen` |

Für Komfortbeleuchtung oder Heizungsprofile lassen sich die Werte in vorhandenen ioBroker-Programmen verwenden. Für eine Abwesenheitsentscheidung prüfe den ausdrücklichen Status AWAY. **`available = false` bedeutet nicht zwangsläufig AWAY**, denn auch NEARBY, RETURNING und UNKNOWN ergeben false. Die V2.0-Testversion legt keine zusätzlichen Haushalts-Sammeldatenpunkte und keine separate UniFi-Integration an.

### Bewohnerkarten, Historie und VIS

Der Adapter 0.1.7 zeigt pro Bewohner Profilbild, Registrierungsstatus, Empfang (Online/Offline), Anwesenheitsstatus, Quelle und letzte gültige Meldung. Online bedeutet, dass kürzlich eine akzeptierte Meldung eingegangen ist, nicht zwingend Anwesenheit.

Über **Bewohner → Historie** siehst du die Statuswechsel der letzten 48 Stunden. Nur tatsächliche Statuswechsel werden gespeichert; fehlende historische Daten werden nicht ergänzt. Der Verlauf steht im Datenpunkt `history` zur Verfügung. Ein zusätzlicher Historienadapter ist dafür nicht nötig.

Für VIS-1 (ab 1.6.1) und VIS-2 mit Unterstützung für ioBroker-Webkomponenten:

1. GeoCheck-Adapter 0.1.7 installieren und den VIS-Editor neu öffnen.
2. Unter **Web components** die **GeoCheck Bewohnerkarte** auswählen.
3. Den Datenpunkt `geocheck.0.residents.MaxMustermann.history` zuordnen.
4. Zeitraum (24 oder 48 Stunden) und bei Bedarf Anzeigename einstellen. Telegram-ID auf öffentlich sichtbaren Ansichten ausblenden.

Die Karte zeigt die vorhandenen Bewohnerdaten und den Verlauf. Die Verwaltung der Bewohner bleibt im ioBroker-Admin. Details stehen in der [Adapter-Anleitung](https://github.com/peoples0815/ioBroker.geocheck).

## 9. Bewohner verwalten

Im Adapter unter **Bewohner**:

| Aktion | Wirkung |
| --- | --- |
| Bewohner hinzufügen | Persönlichen, befristeten QR-Code erzeugen |
| Freigeben | Geprüfte Telegram-ID und Schlüssel zulassen |
| Sperren | Meldungen abweisen und Status UNKNOWN setzen |
| Sperre aufheben | Weitere gültige Nachrichten wieder annehmen |
| Widerrufen | Bisherigen Schlüssel dauerhaft ungültig machen |
| Neu registrieren | Alten Schlüssel ungültig machen und neue Einladung erzeugen |
| Löschen | Registrierung und die zugehörigen Adapter-Datenpunkte entfernen |

Für Widerruf, Neu-Registrierung und Löschen ist eine Bestätigung im Adapter erforderlich. Prüfe vorhandene Aliase und Automationen vor dem Löschen.

### Weitere Bewohner hinzufügen

Erstelle für jede Person eine neue, eigene Einladung; die anderen Haushaltsdaten werden automatisch übernommen. Jeder Bewohner meldet sich mit seinem persönlichen Telegram-Konto an. Die Freigabe erfolgt einzeln anhand der angezeigten numerischen Telegram-ID.

### Smartphone wechseln oder Schlüssel erneuern

1. Stoppe nach Möglichkeit die alte Überwachung und melde Telegram dort ab.
2. Wähle im Adapter den bisherigen Bewohner und **Neu registrieren**. Bestätige den Dialog.
3. Der bisherige Schlüssel wird ungültig; zeige der Person den neuen QR-Code.
4. Auf dem neuen bzw. abgemeldeten Smartphone den QR-Code scannen (beim bereits eingerichteten Gerät über **⋮ → QR-Konfiguration importieren**).
5. Telegram-Anmeldung und ioBroker-Verbindung erneut prüfen und die neue Registrierungsanfrage freigeben.

Ein fremder Nutzer kann einen öffentlichen Telegram-Bot technisch anschreiben. Er erhält dadurch jedoch keinen Zugriff auf die GeoCheck-Anwesenheitsdatenpunkte. Der Adapter verarbeitet nur gültig verschlüsselte und autorisierte Statusmeldungen.

## 10. Datenschutz und App-Sicherheit

- GPS-Auswertung und WLAN-Erkennung erfolgen auf dem Smartphone. Die laufende Statusnachricht enthält keine Koordinaten.
- Die Heimadressabfrage ist eine Ausnahme: Androids Geocoding-Anbieter kann Heimatkoordinaten erhalten.
- Jede Einladung enthält einen zufällig generierten, individuellen 256-Bit-Schlüssel. Die AES-GCM-Verschlüsselung schützt Inhalt und Integrität der Nachrichten. Der QR-Code selbst ist ein vertraulicher Einrichtungsdatensatz und nicht verschlüsselt.
- Der persönliche Schlüssel wird mit Android Keystore abgesichert. Im Adapter wird die Bewohnerdatei verschlüsselt gespeichert; auch der ioBroker-Systemschlüssel und Datensicherungen müssen geschützt werden.
- Telegram kann Kommunikationsmetadaten wie beteiligte Konten, Zeit und die verschlüsselte Nachricht sehen. Die App verbirgt nicht die Nutzung von Telegram an sich.
- Die persönliche Telegram-Sitzung bleibt auf dem Smartphone. Gib nie Bot-Token, Anmeldecodes, Passwörter oder Einladungs-QR-Codes öffentlich weiter.
- Benutze GeoCheck nur mit dem Wissen und Einverständnis der betreffenden Bewohner. Die App ist keine versteckte Ortungslösung.
- Bei Geräteverlust den betreffenden Bewohner im Adapter sperren oder den Schlüssel widerrufen.

## 11. Hilfe bei Problemen

| Problem | Was kann ich tun? |
| --- | --- |
| QR-Code ungültig | Persönlichen V2-Code aus dem Adapter verwenden, Gerätezeit prüfen, bei Ablauf neu ausstellen. V1-QR-Codes funktionieren nicht. |
| Telefonnummer wird abgewiesen | Internationales Format prüfen, z. B. +49, ohne zusätzliche führende Null. |
| Kein Telegram-Code | Offiziellen Telegram-Client prüfen, Nummer und Anmeldestatus überprüfen; nicht wiederholt unnötig Codes anfordern. |
| Telegram-Bot wird nicht gefunden | Botname und Token im Adapter prüfen; neu ausgestellte Einladung verwenden, falls der Botname geändert wurde. |
| Adapterverbindung bleibt rot | Token, Internet, aktive Instanz und konkurrierende Telegram-Instanzen bzw. Webhooks prüfen. |
| Verbindungstest läuft in Timeout | Bewohnerliste aktualisieren, passende Telegram-ID verifizieren und im Adapter freigeben. Test anschließend wiederholen. |
| „Freigabe ausstehend“ | Noch keine normale Meldungsübernahme. Administrator muss genau die betreffende numerische ID bestätigen. |
| Start-Schaltfläche gesperrt | Einrichtung vollständig abschließen, Geräteberechtigungen und ioBroker-Verbindungstest prüfen. |
| GPS zeigt UNKNOWN | Präzisen Standort gewähren, Standortdienst einschalten, Messgenauigkeit, Fix-Alter und Koordinaten prüfen. |
| Heim-WLAN wird nicht erkannt / WLAN-Liste leer | Überwachung stoppen, Heimnetzwerksuche öffnen, Standortzugriff auf „Genau“ stellen, WLAN und Standortdienste einschalten und „Verfügbare WLANs anzeigen“ antippen. Android kann Scans begrenzen; ggf. später erneut suchen oder SSID exakt manuell hinzufügen. |
| Bei gesperrtem Handy keine neuen Meldungen | Prüfe laufenden Vordergrunddienst, Akkuoptimierung, Standortberechtigung, Internet und Diagnose. |
| Telegram bestätigt, ioBroker aktualisiert sich nicht | `last_seen`, Adapter-Log, Freigabe, App-/Adapter-Kompatibilität und Gerätezeit prüfen. Bei gestoppter Überwachung Verbindung testen. |
| Nach Stoppen steht in ioBroker weiterhin HOME | Der letzte Wert bleibt bis zum Statusablauf bestehen, dann UNKNOWN. |
| Nach Neustart oder App-Zwangsstopp kein Tracking | App wieder öffnen und Überwachung starten. |
| Android meldet Signaturfehler bei Update | Nutze eine APK mit derselben vertrauenswürdigen Signatur. Deinstallieren kann Einstellungen und lokale Sitzung löschen. |

Bei einer Fehlermeldung unter [GitHub Issues](https://github.com/peoples0815/GeoCheck/issues) sind App-Version, Adapterversion, Android-Version, Fehlerbeschreibung und anonymisierte Log-Auszüge hilfreich. Niemals QR-Codes, Zugangsdaten, Telegram-IDs oder private Standortinformationen veröffentlichen.

## 12. Versionshistorie und Kompatibilität

| Android-App | IoBroker-Anbindung | Änderungen für Anwender |
| --- | --- | --- |
| **V2.0.4** | **GeoCheck-Adapter V0.1.8 empfohlen** | Aktive WLAN-Suche, gezielte Berechtigungsabfrage, klare Hinweise bei fehlenden Freigaben, WLAN- und Standortdiensten; keine Hintergrundscans. |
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

**GeoCheck V2 ist nicht abwärtskompatibel mit dem früheren PresenceCheck-/GeoCheck-JavaScript.** V2 benötigt den neuen Adapter und eine neue persönliche Einladung. V1.5.1 bleibt für bisherige Installationen separat verfügbar.

V2.0.4 ist eine Testversion. Die Zuverlässigkeit muss auf den verwendeten Android-Geräten und in der eigenen ioBroker-Installation geprüft werden.

---

**GeoCheck – Dein Standort. Dein Smart Home.**

Entwickler: **peoples0815** · © 2026 peoples0815

Ein unabhängiges Projekt für die Hausautomation, kein offizielles Produkt von Telegram oder ioBroker. Für Nutzung und Weitergabe gelten die Lizenzbedingungen des Projekts und der eingesetzten Drittanbieterbibliotheken.
