# GeoCheck – Anwesenheitserkennung für ioBroker

**Android-App V1.5.0 · ioBroker-Script V1.2.1 · Testversion**

GeoCheck (vormals PresenceCheck) ermittelt am Android-Smartphone, ob ein Bewohner zu Hause, in der Nähe, auf dem Heimweg, abwesend oder unbekannt ist. GPS und die aktive Verbindung mit einem selbst gewählten Heim-WLAN bilden die primären Quellen. Die App sendet authentifiziert verschlüsselte Statusmeldungen über den persönlichen Telegram-Direktchat mit einem Bot an ioBroker. UniFi ist nur noch eine optionale positive Rückfallebene.

Kein MQTT-Broker, keine Portfreigaben, kein Telegram-Kanal und kein eigener GeoCheck-Adapter notwendig.

> Testversion: Die Nachrichtenverschlüsselung wurde unabhängig vom Android-Gerät mit Node.js und einem Python-Referenzvektor geprüft. Android-APK-Build und Praxistest der WLAN-Erkennung stehen noch aus. Die Anwesenheitsdaten sind keine alleinige Freigabe für Alarmanlagen oder Türschlösser.

## Versionskompatibilität

| Android-App | ioBroker-Script | Protokoll | Teststand |
| --- | --- | --- | --- |
| V1.5.0 | V1.2.1 | GEOCHECK1 (unverändert; einheitliches GeoCheck-Design und QR-Auswahl) | Kotlin-/QR- und Script-Prüfungen; APK-/Gerätetest offen |
| V1.4.9 | V1.2.1 | GEOCHECK1 (unverändert; Vollbild-Intro, sieben Einrichtungsseiten, neue Übersicht) | Lokale Kotlin-/QR-Prüfung und Script-Tests; APK-/Gerätetest offen |
| V1.4.8 | V1.2.1 | GEOCHECK1 (unverändert; verbindliche Bestätigung des Intro-Hinweises) | Lokale Kotlin-/QR-Prüfung und Script-Tests; APK-/Gerätetest offen |
| V1.4.7 | V1.2.1 | GEOCHECK1 (unverändert; Intro, QR-Einrichtung, App-Sicherheit) | Lokale Kotlin- und Script-Prüfungen; APK-/Gerätetest offen |
| V1.4.6 | V1.2.1 | GEOCHECK1 (unverändert; Bedienung und App-Sperre) | Kotlin-Quellcode, QR-Unit-Tests und Script-Tests bestanden; APK-/Gerätetest offen |
| V1.4.5 | V1.2.1 | GEOCHECK1 (unverändert; QR-Scanner-Buildfix) | Android-Build/Praxistest offen |
| V1.4.4 | V1.2.1 | GEOCHECK1 (unverändert; neutrale Smart-Home-Animation) | Android-Build/Praxistest offen |
| V1.4.3 | V1.2.1 | GEOCHECK1 (unverändert; QR-Einrichtung) | Script-Tests bestanden; Android-Build/QR-Praxistest offen |
| V1.4.2 | V1.2.1 | GEOCHECK1 (verschlüsselt, Rückantwort, Pflicht-Direktchat-ID) | Script-Tests; Android-/Telegram-Praxistest offen |
| V1.4.1 | V1.2.0 oder V1.2.1 | GEOCHECK1 (verschlüsselt, inklusive Rückantwort) | Script-Tests bestanden; Android-Benachrichtigungs-/Praxistest offen |
| V1.4.0 | V1.2.0 oder V1.2.1 | GEOCHECK1 (verschlüsselt, inklusive Rückantwort) | Script- und simulierte Rückantwort-Tests bestanden; Android-/Telegram-Praxistest offen |
| V1.3.1 | V1.1.0, V1.2.0 oder V1.2.1 | GEOCHECK1 (verschlüsselt) | Script-Tests bestanden; APK-/Praxistest offen |
| V1.3.0 | V1.1.0, V1.2.0 oder V1.2.1 | GEOCHECK1 (verschlüsselt) | Script-Tests bestanden; APK-/Praxistest offen |
| V1.0.0–V1.2.0 | V1.0.0 | PRESENCECHECK (Klartext) | Ältere Entwicklungsstände |

Ab App V1.4.2 (einschließlich V1.5.0) wird für die Einrichtungsprüfung Script V1.2.1 (oder ein neuerer protokollkompatibler Stand) benötigt. Für V1.4.0/V1.4.1 ist mindestens V1.2.0 erforderlich. Ältere verschlüsselte Meldungen bleiben mit V1.2.1 kompatibel, sobald alle Telegram-Direktchat-IDs korrekt konfiguriert sind. Beim Update von einer älteren Script-Version das bisherige Script ersetzen (nicht parallel betreiben), den privaten Code und die individuellen Personen-/WLAN-Einstellungen übernehmen und den einmaligen Verbindungstest erneut durchführen. Beim reinen App-Update von V1.4.2 auf V1.4.3 bis V1.5.0 bleibt Script V1.2.1 und eine bestehende erfolgreiche Einrichtung unverändert. APK, ioBroker und README aufeinander abstimmen.

## 1. Funktionsweise

```mermaid
flowchart TD
    A[GPS und Heim-WLAN] --> B[GeoCheck berechnet Status lokal]
    B --> C[AES-256-GCM mit privatem Code]
    C --> D[Telegram-Direktchat mit Bot]
    D --> E[ioBroker Telegram-Adapter]
    E --> F[JavaScript entschlüsselt und prüft]
    G[UniFi optional bei unbekanntem App-Status] --> F
    F --> H[Anwesenheitsdatenpunkte]
```

| GPS | Heim-WLAN | App-Status |
| --- | --- | --- |
| HOME | Verbunden | HOME (BOTH) |
| HOME | Nicht verbunden/unbekannt | HOME (GPS) |
| UNKNOWN/NEARBY/RETURNING | Verbunden | HOME (WIFI) |
| AWAY | Verbunden | UNKNOWN, erneute Standortprüfung |
| NEARBY | Nicht verbunden | NEARBY |
| RETURNING | Nicht verbunden | RETURNING |
| AWAY | Nicht verbunden | AWAY |
| UNKNOWN | Nicht verbunden | UNKNOWN |

Die tatsächliche WLAN-Verbindung zählt, nicht ein bloß sichtbares oder gespeichertes Netzwerk. Kein IP- oder MAC-Abgleich des Smartphones. Ein identischer SSID-Name kann jedoch auch in einem fremden WLAN vorkommen; WLAN allein ist kein kryptografischer Ortsnachweis. Ein Verbindungsverlust allein führt nie zu AWAY. Beim Wechsel der Erkennungsquelle kann vorübergehend UNKNOWN auftreten, wenn eine neue GPS-Messung benötigt wird.

Die App sendet beim Status- oder Quellenwechsel und bei verfügbaren neuen Messzeitpunkten ungefähr alle 5 Minuten. GPS-Abfragen: HOME 120 s, NEARBY 30 s, RETURNING 15 s, AWAY 60 s, UNKNOWN 15 s. Bei fehlendem oder älterem GPS außerhalb des Heim-WLANs zusätzliche Einzelabfrage höchstens einmal pro Minute. Android kann Termine verzögern. Der Heimweg wird aus Annäherung geschätzt, nicht aus einer Navigation.

## 2. Voraussetzungen

- Android 8 (API 26) oder neuer mit Google Play Services.
- Aktives persönliches Telegram-Konto pro Bewohner, Internetverbindung, genauer Standort und (bei Android 13+) Benachrichtigungsfreigabe.
- Telegram-Bot (ein gemeinsamer Bot für alle Bewohner).
- Telegram API-ID und API-Hash für die persönliche App-Anmeldung.
- ioBroker mit Telegram-Adapter und JavaScript-Adapter, Node.js mit dem eingebauten Modul `crypto`.
- Script `iobroker/PresenceCheck-V1.2.1.txt` aus diesem Archiv.
- Optional vorhandene UniFi-Anwesenheitsdatenpunkte.
- Ein privat festgelegter achtstelliger Verschlüsselungscode.

## 3. Telegram einrichten

### Bot für ioBroker

1. In der normalen Telegram-App [@BotFather](https://t.me/BotFather) öffnen.
2. `/newbot` eingeben, einen sichtbaren Namen wie GeoCheck und einen freien Bot-Benutzernamen mit Endung `bot` vergeben.
3. Den ausgegebenen Bot-Token sicher aufbewahren. Einen bestehenden separaten GeoCheck-Bot kann man weiterverwenden.
4. Den neuen Bot im Direktchat öffnen und **Starten** wählen. Keine Gruppe und keinen Kanal erstellen.

### API-ID und API-Hash für GeoCheck

1. [my.telegram.org](https://my.telegram.org) öffnen (in GeoCheck bei der Ersteinrichtung verlinkt).
2. Persönliche Telegram-Telefonnummer im internationalen Format eingeben, Anmeldung mit dem Telegram-Code bestätigen.
3. **API development tools** öffnen, ggf. Anwendung erstellen (App title: GeoCheck, Short name: GeoCheckApp, Platform: Android).
4. Numerische API-ID und API-Hash kopieren; später in GeoCheck eintragen.

Bot-Token, API-Hash und den neuen Nachrichtencode niemals verwechseln. Der API-Hash wird ausschließlich für die Telegram-Anmeldung verwendet und ist nicht Bestandteil der übertragenen Präsenzmeldung. Bei öffentlich gewordenem Bot-Token über BotFather widerrufen/erneuern.

Offizielle Dokumentation: [Telegram API-ID](https://core.telegram.org/api/obtaining_api_id), [Telegram Bots](https://core.telegram.org/bots/features#botfather).

## 4. ioBroker einrichten

1. Im Admin unter **Adapter** Telegram und JavaScript installieren, sofern noch nicht vorhanden.
2. Im Bereich **Instanzen** eine separate Telegram-Instanz für GeoCheck einrichten, Bot-Token eintragen, speichern und starten. In der Polling-Konfiguration benötigt ioBroker keine eingehenden Verbindungen aus dem Internet.
3. Jeder Bewohner öffnet seinen Direktchat mit dem Bot, startet ihn und sendet im normalen Telegram-Direktchat den Befehl `/password <Adapter-Passwort>` zur Freigabe. Die Schritte im nächsten Abschnitt beachten.
4. Eine normale Nachricht `test` an den Bot senden. Im Admin unter **Objekte** die Datenpunkte `telegram.1.communicate.request` und `telegram.1.communicate.requestChatId` kontrollieren (Instanznummer ggf. ersetzen).
5. Den vom Adapter vorangestellten Absendernamen exakt notieren, beispielsweise `[Max Mustermann]test`. Die positive numerische Direktchat-ID aus `requestChatId` für jeden Bewohner ermitteln; diese ist Pflicht.
6. Das vollständige Script `iobroker/PresenceCheck-V1.2.1.txt` unter **Skripte** als JavaScript einfügen. Bestehende individuelle Konfigurationen (Code, Instanz, Personen und optionale UniFi-Aliase) vorher sichern und übernehmen. Nicht beide Scriptversionen gleichzeitig laufen lassen.

### Telegram-Adapter absichern und Bewohner freigeben

In der ausschließlich für GeoCheck verwendeten Telegram-Instanz:

| Einstellung | Empfohlener Wert |
| --- | --- |
| Passwort / Passwort (wiederholen) | Eigenes starkes Adapter-Passwort |
| Speichere Nutzer-IDs zur Vermeidung einer erneuten Passwortabfrage | Aktiv |
| Neue Benutzer nicht akzeptieren | Während der Registrierung kurz aus, danach aktiv |
| Benutzername anstatt Vorname von Benutzern speichern | Aus, falls bisher der Vorname als `telegramName` verwendet wird |
| Speichern der Mediendateien | Aus |
| Erlaube Zustandssteuerung | Aus |
| Proxy verwenden | Aus, sofern nicht erforderlich |

1. Einstellungen speichern. In Telegram den **GeoCheck-Bot** öffnen (nicht BotFather), `/start` und danach `/password <Adapter-Passwort>` senden. Das Passwort ist das im ioBroker-Adapter, nicht das Telegram-Kontopasswort oder der GeoCheck-Verschlüsselungscode.
2. Jeder Bewohner sendet danach `test`. Sofort unter **Objekte** die Werte `telegram.X.communicate.request` (Absender in eckigen Klammern) und `telegram.X.communicate.requestChatId` (positive Direktchat-ID) ablesen und in sein Objekt im Script eintragen.
3. Sobald alle vorgesehenen Benutzer freigegeben sind, **Neue Benutzer nicht akzeptieren** aktivieren und speichern. Neue Bewohner später nur vorübergehend zulassen, registrieren und erneut sperren.
4. Zum Neu-Anmelden eines bereits bekannten Bewohners zuerst eine Testnachricht senden; falls der Adapter eine Passwortfreigabe verlangt, wie oben authentifizieren. Die im Script hinterlegte tatsächliche ID und der Absender müssen übereinstimmen. Bereits gespeicherte fremde Nutzer sind durch die Sperre neuer Anmeldungen nicht automatisch entfernt; gegebenenfalls in der Nutzerverwaltung der Instanz vorhandene Berechtigungen überprüfen.

Telegram selbst lässt das Anschreiben eines Bots durch andere Nutzer grundsätzlich zu. Der Adapter und das Script begrenzen die Verarbeitung, nicht die Erreichbarkeit des Bots in Telegram. Das Script beantwortet keine unberechtigten GeoCheck-Nachrichten. Der Adapter kann unabhängig davon eigene Systemantworten ausgeben. Die zusätzliche Nutzerfreigabe ist wichtig, weil der Adapter Nachricht und Chat-ID in getrennten Datenpunkten veröffentlicht.

Offizielle [Dokumentation des Telegram-Adapters](https://github.com/iobroker-community-adapters/ioBroker.telegram/blob/master/docs/en/README.md#advanced-security).

### Code festlegen

Im Script steht absichtlich kein voreingestellter Schlüssel:

```javascript
const MESSAGE_CODE = ''; // Hier den eigenen privaten Code eintragen.
const ALLOW_LEGACY_PLAINTEXT = false;
```

Genau acht druckbare ASCII-Zeichen ohne Leerzeichen: mindestens ein Buchstabe, eine Zahl und ein Sonderzeichen. Groß-/Kleinschreibung beachten. Einen zufälligen Code verwenden, niemals den API-Hash oder Bot-Token. Bei Anführungszeichen bzw. Backslash muss im JavaScript-String korrekt escaped werden. Der echte Code gehört nur ins lokale ioBroker-Script und auf die Smartphones, **nicht** ins GitHub-Repository, in Screenshots oder an Telegram.

Ohne gültigen Code startet das Script im normalen verschlüsselten Modus nicht. `ALLOW_LEGACY_PLAINTEXT` bleibt auf `false`; `true` ist nur eine ausdrückliche vorübergehende Altversions-Testoption. Die neue App selbst sendet nie Klartext. Der bisherige Schalter `ALLOW_MANUAL_MESSAGES` existiert nicht mehr.

### Instanz und Personen

```javascript
const sensors = {
    telegram: 'telegram.1.communicate.request',
    telegramChat: 'telegram.1.communicate.requestChatId'
};
const personConfig = [
    {
        name:         'MaxMustermann',
        telegramName: 'Max Mustermann',
        telegramID:   '', // Pflicht: echte positive Direktchat-ID
        availableID:  null,
        lastSeenID:   null,
        healthID:     null
    },
];
```

- `name`: exakt gleiche Kennung wie in GeoCheck (ASCII-Buchstaben, Zahlen, Unterstrich, Bindestrich; keine Leerzeichen).
- `telegramName`: exakt der Absender in eckigen Klammern des Adapter-Datenpunkts; nicht zwingend der @Benutzername.
- `telegramID`: tatsächliche positive Direktchat-ID (z. B. als Zahlen-String), für jede Person verpflichtend und eindeutig. Leere, negative, ungültige oder doppelte IDs verhindern den Scriptstart. Keine Kanal-/Gruppen-ID verwenden.
- `availableID`, `lastSeenID`: optional die vorhandenen UniFi-Aliase übernehmen, z.B. `alias.0.Bewohner.MaxMustermann.AVAILABLE` und `alias.0.Bewohner.MaxMustermann.last_seen`. Im Beispielscript sind solche Beispielpfade bereits enthalten. Ohne UniFi alle drei WLAN-IDs auf `null` setzen.
- `healthID`: optionaler tatsächlicher Boolean-Gesundheitsindikator der WLAN-Quelle. Kein künstliches dauerhaftes true.

Weitere Bewohner als weitere Objekte ergänzen. Gemeinsamer Bot, gemeinsamer Code; pro Person eigener Telegram-Account, eigene Kennung, echter Absendername und eindeutige Direktchat-ID. Der Code ist kein individueller Identitätsnachweis.

### Laufzeiteinstellungen

| Einstellung | Standard | Bedeutung |
| --- | --- | --- |
| TEST_MODE | false | Ergebnisdatenpunkte schreiben; true nur auswerten/protokollieren. |
| logLevel | 1 | 0 Warnungen, 1 Statuswechsel, 2 zusätzlich akzeptierte App-Nachrichten. |
| gpsTimeoutMin | 45 | Gültigkeit der App-Meldung (Minuten). |
| wifiTimeoutMin | 5 | Aktualität der UniFi-WLAN-Quelle. |
| awayDelaySec | 120 | Verzögerung bis bestätigtem AWAY. |
| checkIntervalSec | 15 | Regelmäßige Auswertung in Sekunden. |

Script speichern und aktivieren. Erwartetes Startlog: `GeoCheck Script V1.2.1 gestartet, Testmodus: false`. Eine Warnung zur fehlenden atomaren Absenderprüfung bleibt beabsichtigt.

## 5. APK über GitHub erstellen

1. `GeoCheck-Android-V1.5.0.zip` unverändert in das Hauptverzeichnis des bestehenden GitHub-Repositorys hochladen.
2. Die im ZIP enthaltene `.github/workflows/build-apk.yml` ins Repository übernehmen und die ältere Workflow-Datei ersetzen.
3. Änderungen committen. Unter **Actions → GeoCheck APK** den aktuellen Build abwarten.
4. Bei Erfolg Artifact `GeoCheck-APK-V1.5.0` herunterladen, entpacken und `GeoCheck.apk` installieren.
5. Sichtbare App-Version `V1.5.0` prüfen.

Archiv, Workflow, Artifact und APK-Dateiname heißen ab V1.4.6 GeoCheck. Android-Paketname `de.presencecheck`, Datenpunkthauptpfad und Nachrichtenformat bleiben kompatibel. Das bestehende GitHub-Repository muss nicht umbenannt werden; eine optionale Umbenennung in GeoCheck kann der Eigentümer selbst vornehmen. GitHub erzeugt Debug-APKs; Builds können unterschiedliche Signaturen haben. Bei verweigertem Update nicht vorschnell deinstallieren, da lokale Konfiguration, Code und Telegram-Sitzung verloren gehen können.

## 6. GeoCheck einrichten

### App-Sperre und App-Sicherheit (V1.5.0)

Bei einer neuen Installation erfolgt während des gesamten ersten Einrichtungsassistenten keine Geräteauthentifizierung. Erst nach erfolgreichem Abschluss wird die App-Sperre aktiviert. Bestehende verifizierte Installationen behalten den Schutz. Unter ⋮ → **App-Sicherheit** ist die App-Sperre nach einer separaten Authentifizierung einstellbar. Standard: zwei Minuten Karenzzeit bei einem App-Wechsel (Sofort, 30 Sekunden, 1, 2, 5 oder 10 Minuten einstellbar), zusätzlich sofortige Sperre beim Ausschalten des Displays. Ein Prozessneustart erfordert bei aktivierter App-Sperre erneut die Authentifizierung. Die beiden Schalter „App beim Öffnen schützen“ und „Konfiguration teilen schützen“ sind standardmäßig aktiviert und getrennt einstellbar. Änderungen an den Sicherheitseinstellungen erfordern immer eine separate Geräteauthentifizierung. Der QR-Schutz erfordert bei aktivierter Option vor jeder Anzeige eine separate Geräteauthentifizierung, unabhängig von der App-Sperre. Den QR-Schutz wegen vertraulicher API- und Heimatdaten möglichst aktiviert lassen.

Auf Android 11 und neuer wird starke Biometrie oder die vorhandene Displaysperre verwendet, auf älteren unterstützten Android-Versionen die Geräte-PIN, das Muster oder Passwort. Bei Abbruch bleibt die geschützte Aktion gesperrt. GeoCheck erfasst keine biometrischen Daten; die App-Sperre ist kein zusätzlicher Verschlüsselungscontainer für lokale Einstellungen. Die Standortüberwachung läuft unabhängig weiter. Unsichere kurze App-Wechsel werden durch die einstellbare Karenzzeit bewusst zugelassen; bei hoher Schutzanforderung Sofort wählen. Bildschirmaufnahmen sind soweit von Android unterstützt gesperrt.

### Willkommensbildschirm und QR-Konfiguration (ab V1.4.3)

Beim ersten Start läuft ein überspringbares, bildschirmfüllendes Vollbild-Intro mit kontrastreichen Text-Overlays (drei Sequenzen à sieben Sekunden) und ruhiger Bewegung, dem Hinweis „Nicht für Alarmanlagen, Zutrittskontrolle oder sicherheitsrelevante Steuerungen verwenden“ und einem Übergang in die kompakte Beispielanimation. Der letzte Bildschirm bleibt stehen, bis der Benutzer **Ich habe verstanden** anklickt und mit **Weiter zur Einrichtung** bestätigt. Der Button ist zuvor gesperrt. Überspringen, App-Wechsel oder deaktivierte Systemanimationen führen weiterhin zur Bestätigung; erst die gespeicherte Zustimmung erlaubt den Übergang. Der Hinweis bleibt im Einrichtungsbildschirm sichtbar. Bei deaktivierten Systemanimationen entfallen die bewegten Intro-Übergänge. Eine rein lokale, animierte Szene mit Haus, Fußgänger, Fahrzeug und symbolischen Datenpaketen veranschaulicht die Anwesenheitserkennung. Die angezeigten Beispielzustände sind keine Live-Meldungen. Die Animation sendet nichts und verwendet kein GPS. Das Haus und die Beispielzustände sind ab V1.4.4 neutral mit „Smart Home“ beschriftet. Das ioBroker-Logo wird nicht mehr ausgeliefert; GeoCheck ist ein unabhängiges Projekt. Bei ausgeschalteten Android-Animationen bleibt die Darstellung statisch.

- **Manuelle Einrichtung:** wie bisher Botname, API-ID und API-Hash selbst eingeben.
- **Konfiguration importieren:** mit der Kamera einen GeoCheck-Haushalts-QR-Code scannen und die Übernahme bestätigen. Die Kamera-Freigabe erfolgt beim Scannen; manuelle Einrichtung benötigt sie nicht. Nach einem QR-Import sind API-ID, API-Hash und der Link zu my.telegram.org in der Anmeldeoberfläche verborgen. Die übernommenen API-Daten werden intern verwendet. Die ausdrücklich gewählte manuelle API-Eingabe im Menü (nur vor Öffnen der Telegram-Sitzung) entfernt die übernommenen API-Daten wieder. Ältere QR-Importe aus V1.4.6 hatten noch keine gespeicherte Kennzeichnung.
- **Konfiguration teilen:** auf einem bereits eingerichteten Gerät im Drei-Punkte-Menü öffnen. Der QR-Code wird lokal erzeugt. Er enthält Botname, API-ID, API-Hash, Heimatkoordinaten, drei Radien und bis zu zwölf Heim-WLAN-Namen. Keine Person, Telefonnummer, Profilbilder, Telegram-Sitzung, Passwörter oder Nachrichtenverschlüsselungscode.
- Der QR-Code ist nicht verschlüsselt, enthält vertrauliche API-/Standortdaten und ist nur für persönlich anwesende, vertrauenswürdige Bewohner bestimmt. Bei aktiviertem QR-Schutz (Standard) ist vor jeder Anzeige eine weitere Android-Authentifizierung erforderlich. Die Schaltfläche „Vergrößern“ dient zur besseren Lesbarkeit auf dem Display; kein Export in andere Apps. Der Anzeigedialog wird nach 60 Sekunden oder beim Wechsel in den Hintergrund geschlossen und sperrt Screenshots soweit Android dies unterstützt. Nicht öffentlich posten; der QR-Code ist nicht selbst verschlüsselt.
- Auf dem neuen Gerät wählt jeder Bewohner seinen eigenen Namen und sein Profilbild, meldet sich persönlich bei Telegram an und bestätigt den siebenstufigen Einrichtungsassistenten sowie Bot-Freigabe und ioBroker-Test. Empfangene Haushaltsdaten werden nicht als bereits verifizierte Einrichtung behandelt.
- Bestehende Nutzer bekommen die Willkommensanimation nicht erneut aufgezwungen. Solange keine Telegram-Sitzung geöffnet ist, kann der QR-Import auch über das Drei-Punkte-Menü der Anmeldung aufgerufen werden.

Telegram bleibt der einzige Übertragungsweg; kein HTTPS-/MQTT-Dienst, keine neuen ioBroker-Datenpunkte. Script V1.2.1 muss nicht ersetzt werden, sofern es bereits aktuell ist.

### Einrichtungsassistent: sieben Seiten (V1.4.9)

1. **Profil erstellen:** Alex, Robin oder ein eigenes Foto auswählen. Die Auswahl führt automatisch zur nächsten Seite.
2. **Kontodaten:** Name, Botname, Telegram-API-ID, API-Hash, Link zu my.telegram.org und „Mit Telegram verbinden“. Nach QR-Import bleiben die API-Felder und der Link ausgeblendet.
3. **Telegram - Anmeldung:** Telefonnummer, Code anfordern, Telegram öffnen, Code bestätigen und bei Bedarf Telegram-Passwort/E-Mail. Die App versucht den Telegram-Servicechat zu öffnen; abhängig von Telegram-Version und Anmeldeart wird gegebenenfalls nur Telegram geöffnet. Anmeldecode manuell eingeben oder über Androids normale Einfügefunktion verwenden. Der Öffnen-Button verschwindet nach erfolgreichem Aufruf und erscheint bei einer neuen Codeanforderung wieder. Keine automatische Codeauslese.
4. **Standort:** Breitengrad, Längengrad oder „Aktuellen Standort übernehmen“. Die Standortfreigabe wird bei dieser Aktion abgefragt. Für die Adresskontrolle können Koordinaten an Androids Geocoding-Anbieter übermittelt werden (Hinweis vor Erfassung). Die ermittelte Adresse wird danach automatisch angezeigt, sofern verfügbar, und nicht per Telegram versendet. Bei manuell eingegebenen Koordinaten wird beim ersten Weiter-Tippen die Adresssuche ausgelöst, danach kann bestätigt werden.
5. **Entfernungseinstellungen:** Heimradius (mind. 100 m), Nahradius und äußerer Radius (max. 100 km), aufsteigend. Standard 150 / 1.000 / 10.000 m.
6. **Einrichtung Netzwerke:** WLAN hinzufügen, aktuelle und sichtbare WLANs auswählen, speichern oder ausdrücklich „Nur GPS – kein WLAN“ wählen. Abbrechen fragt vor dem Schließen der App nach.
7. **Verschlüsselung:** Den achtstelligen Code speichern oder einen bereits gespeicherten Code bestätigen. Abbrechen fragt vor dem Schließen der App nach.

Anschließend folgen bei Bedarf ausdrücklich bestätigte Android-Berechtigungen (z. B. bei manueller Koordinateneingabe) und die Akkuempfehlung sowie die gegliederten Dialoge **Bot-Freigabe** und **ioBroker-Verbindung**. Die primäre Standortfreigabe erfolgt erst nach einer entsprechenden Benutzeraktion. Der Verbindungstest zeigt eine lokale Logo-Animation mit umlaufendem grünen Punkt; nach Erfolg erscheinen ein illustrierter Daumen nach oben und die Zusammenfassung der Prüfungen. Erst dann ist die Einrichtung abgeschlossen.

Bei einem Update bestehender vollständig verifizierter Installationen bleiben vorhandene Daten erhalten; fehlende Bestätigungen werden nachgeholt. Bei abgebrochener Einrichtung werden gespeicherte Schritte erneut verwendet. Auf der Übersicht bleiben Profil, Anwesenheitsstatus und Steuerung sichtbar; Heimatposition und Entfernungseinstellungen sind standardmäßig eingeklappt. Über ⋮ sind Diagnose, Benachrichtigungen, Heimnetzwerksuche, Nachrichtenverschlüsselung, App-Sicherheit und Konfiguration teilen verfügbar. Ein geänderter Code oder eine neue Telegram-Anmeldung erfordert eine neue Bestätigung.

### Einmaliger ioBroker-Verbindungstest

Die App sendet eine verschlüsselte Nachricht im gleichen GEOCHECK1-Umschlag, mit internem Typ `GEOCHECK_CHECK`, Personenkennung, aktuellem Zeitstempel und zufälliger Prüf-ID. Script V1.2.1 prüft zuerst den exakten Absender und die hinterlegte positive Direktchat-ID. Erst danach wird entschlüsselt und die Personenkennung diesem Bewohner zugeordnet. Das Script kontrolliert die Existenz der Ergebnisdatenpunkte und führt grundlegende Auswertungsprüfungen durch. Bei `TEST_MODE = true` wird kein OK gemeldet. Die verschlüsselte Antwort `GEOCHECK_ACK` enthält dieselbe Prüf-ID, die Personenkennung, einen Zeitstempel, Script-Version und Prüfergebnis. Die App akzeptiert nur eine passende Antwort aus dem konfigurierten Bot-Direktchat.

- Der Rückversand nutzt `sendTo('telegram.X', 'send', {chatId, text})`. Die Instanz wird aus der konfigurierten Telegram-Eingabe-ID ermittelt. Es wird niemals an alle Nutzer gesendet. `requestChatId` muss eine korrekte positive Direktchat-ID liefern; `telegramID` muss pro Person gesetzt sein und exakt übereinstimmen.
- Keine zusätzlichen ioBroker-Datenpunkte und keine Änderungen an den Anwesenheitszuständen durch den Test.
- Die App wartet maximal 60 Sekunden. Bei fehlender Bestätigung Code, Script-Version, Telegram-Bot-/Benutzerfreigabe, Direktchat-ID, Gerätezeit und `TEST_MODE` prüfen; erneuter Versuch ist möglich.
- Ein Erfolg bestätigt die bidirektionale Telegram-Übertragung, die Verschlüsselung, die konfigurierte Person, vorhandene Ausgabedatenpunkte und grundlegende Logik. Er beweist weder einen aktuellen GPS-Fix noch die dauerhafte Erreichbarkeit oder eine echte Datenpunktänderung. Die Diagnose zeigt den gespeicherten Einrichtungsnachweis, keine Live-Verbindungsquittierung.
- Sämtliche Tests sind freiwillig ausgelöst; keine regelmäßige Rückantwort auf normale Anwesenheitsmeldungen.

### Menü ⋮ → Heimnetzwerksuche

Bei gestoppter Überwachung die drei Punkte oben rechts öffnen und **Heimnetzwerksuche** wählen.

- **Aktuelles WLAN übernehmen**: ein aktuell auslesbares verbundenes WLAN hinzufügen.
- **Verfügbare WLANs anzeigen**: aus der vom Betriebssystem bereitgestellten Scanliste wählen. Die Liste kann unvollständig oder veraltet sein; App erzwingt keine häufigen aktiven Scans.
- WLAN-Name manuell eingeben und hinzufügen.
- Mehrere SSIDs möglich; Einträge entfernen und **Speichern** wählen.
- Leere Liste = GPS-Erkennung ohne App-Heim-WLAN.
- Keine WLAN-Passwörter erforderlich. Android gestattet normalen Apps nicht die vollständige Liste aller gespeicherten WLANs. Genauer Standort, aktivierte Standortfunktion und Zugriff auf WLAN-Informationen sind für die Namensabfrage notwendig.

### Menü ⋮ → Nachrichtenverschlüsselung

1. Bei gestoppter Überwachung die drei Punkte oben rechts öffnen. Solange auf der Standortseite kein gültiger lokaler Code gespeichert ist, leuchtet das Menü dezent orange und pulsiert (bei deaktivierten Systemanimationen dauerhaft orange).
2. **Nachrichtenverschlüsselung** auswählen.
3. Exakt denselben achtstelligen Code aus dem lokalen ioBroker-Script eingeben.
4. **Speichern** tippen. Danach hört der Menühinweis auf und die drei Punkte erscheinen wieder normal.

Der gespeicherte Code wird nicht im Klartext angezeigt; er ist über Android Keystore geschützt gespeichert. Beim Ändern den neuen Code stattdessen erneut eingeben. Ohne gültig gespeicherten Code sind Start und Testmeldung deaktiviert. Ein lokal gespeicherter Code wird nicht automatisch mit dem Script abgeglichen; die Funktionsprüfung erfolgt über die Testmeldung und ioBroker.

### Menü ⋮ → Benachrichtigungen (ab V1.4.1)

Im Untermenü können die gewünschten lokalen Android-Ereignisbenachrichtigungen einzeln per Checkbox eingestellt und gespeichert werden. Die Auswahl ist auch während der Standortüberwachung änderbar.

| Bereich | Checkbox | Auslöser |
| --- | --- | --- |
| Verbindungen | Telegram | Verbunden / getrennt |
| Verbindungen | Bot | Erreichbar / nicht erreichbar |
| Verbindungen | GPS | Gültiger GPS-Fix / kein gültiger Fix |
| Verbindungen | Heim-WLAN | Verbunden / nicht verbunden / Status unbekannt, sofern ein Heimnetz eingerichtet ist |
| Anwesenheit | HOME | Zu Hause |
| Anwesenheit | NEARBY | In der Nähe |
| Anwesenheit | RETURNING | Auf dem Heimweg |
| Anwesenheit | AWAY | Abwesend |
| Anwesenheit | UNKNOWN | Unbekannt |

Alle Checkboxen sind standardmäßig deaktiviert. Verbindungsbenachrichtigungen entstehen nur bei Zustandswechseln; beim ersten Ermitteln wird der Ausgangszustand still erfasst. Optionale Meldungen sind während der Ersteinrichtung unterdrückt. Bei Anwesenheit wird auch der erste gültige Status des gestarteten Dienstes nur als Basislinie verwendet; erst spätere Änderungen können eine Meldung auslösen. Keine rückwirkenden Meldungen beim Einschalten einer Checkbox. Identische Statusmeldungen und regelmäßige Übertragungen erzeugen keine weiteren Benachrichtigungen. Das anfängliche UNKNOWN beim Start wird nicht als Statuswechsel gemeldet.

Telegram/Bot werden während des laufenden App-Prozesses beobachtet, GPS/Heim-WLAN/Anwesenheit während der aktiven Standortüberwachung. Die Meldungen entstehen lokal auf dem Smartphone, nicht über Telegram oder ioBroker. Sie beziehen sich auf die App-Zustände, nicht auf den erst später durch ioBroker bestätigten kombinierten Status. Ein bestätigter Einrichtungs-Check ist keine dauerhafte Empfangsquittung.

In Android existieren eigene Kanäle **Verbindungsänderungen** und **Anwesenheitsänderungen**. Die Android-Systemfreigabe und jeweilige Kanaleinstellungen gelten zusätzlich zu den Checkboxen. Über **Android-Systemeinstellungen öffnen** lassen sich die Systemeinstellungen öffnen. Die erforderliche laufende Standortdienst-Benachrichtigung ist unabhängig von den optionalen Ereignismeldungen. Sie wird als generische, standardmäßig lautlose Anzeige ohne laufende Statusinformationen eingerichtet. Die tatsächlichen Android-Kanaleinstellungen bleiben vom Benutzer steuerbar.

### Betrieb

- Den genauen Standort und Benachrichtigungen zulassen. Fehlende Pflichtberechtigungen blockieren den Start.
- Bei Bedarf Android-Akkuoptimierung für GeoCheck einschränken.
- Grüne Schaltfläche **Überwachung starten**, rote Schaltfläche **Überwachung stoppen**.
- Testmeldung, Telegram-Abmeldung und Änderung von Heim-WLAN/Code nur bei gestoppter Überwachung.
- LEDs: Telegram, Bot, GPS, WLAN. Der WLAN-Status ist eine App-Information; die Namen bleiben lokal.
- Diagnose unter ⋮: aktuelles WLAN, Heim-WLAN-Status, Erkennungsquelle, Code vorhanden, GPS-Qualität, Grund für UNKNOWN, Messzeitpunkte, gespeicherter ioBroker-Einrichtungsnachweis und Telegram-Sendebestätigung.
- Sichtbarer Standortdienst; kein automatischer Start nach Geräte-Reboot.

## 7. Nachrichtenverschlüsselung und Test

Interner Klartext (nur vor der Verschlüsselung und nach der Entschlüsselung):

```text
PRESENCECHECK|MaxMustermann|HOME|1798155894804|WIFI
```

Quellenkennung: GPS / WIFI / BOTH / NONE. Der über Telegram transportierte Text sieht stattdessen so aus:

```text
GEOCHECK1|<salt>|<nonce>|<verschlüsselter-text-und-authentifizierungstag>
```

Alle binären Teile sind Base64url ohne Padding kodiert. Das Präfix ist öffentlich. AES-256-GCM mit zufälligem 16-Byte-Salt, zufälligem 12-Byte-Nonce und 128-Bit-Tag; Schlüsselableitung PBKDF2-HMAC-SHA256 mit 600.000 Iterationen. Der Präfix ist als zusätzliche authentifizierte Information eingebunden. Falsche Schlüssel oder manipulierte Nachrichten werden abgewiesen. Wiederholte bzw. zu alte Messzeitstempel werden verworfen. Nach Script-Neustart dient der bisherige letzte Empfangszeitpunkt als konservative Wiederholungsgrenze; dadurch kann eine verzögerte Meldung verworfen werden.

**Grenze des Schutzes:** Ein achtstelliger Code hat begrenzte Entropie. PBKDF2 erschwert Passwortversuche, verhindert aber kein Offline-Raten. Der Telegram-Absender, der Empfänger, Nachrichtenzeitpunkte und die Länge bleiben für Telegram sichtbar. Alle Bewohner mit demselben Code können prinzipiell gültige Nachrichten erzeugen. Das Script filtert zusätzlich Absender und verpflichtende Direktchat-ID, aber der Adapter stellt diese getrennt bereit. Keine alleinige Sicherheits-/Alarmfreigabe.

### Funktionstest

1. In ioBroker `TEST_MODE = false`, `logLevel = 2` setzen. `ALLOW_LEGACY_PLAINTEXT = false` belassen.
2. In GeoCheck bei gestoppter Überwachung **Testmeldung UNKNOWN senden** antippen.
3. Unter `telegram.1.communicate.request` sollte nur der Absender plus GEOCHECK1-Nachricht erscheinen, nicht der Klartext.
4. Im Log sollte `GeoCheck: MaxMustermann – App UNKNOWN (NONE)` erscheinen; `gps` und `lastSeen` kontrollieren.
5. Zu Hause Überwachung starten und Heim-WLAN verbinden. App meldet HOME auch ohne gültigen GPS-Fix, sofern kein eindeutiger Widerspruch vorliegt. WLAN deaktivieren: bei gültigem GPS HOME bleibt HOME; bei fehlendem Fix UNKNOWN.
6. Heimradius verlassen, später Heimweg testen. App-AWAY wird ohne UniFi nach 120 Sekunden als kombiniertes AWAY gesetzt. Fehler oder widersprüchliche Quellen dürfen nicht unmittelbar Abwesenheit auslösen.

Bei regulären Präsenzmeldungen bestätigt Telegram allein die Übermittlung an Telegram, nicht ioBroker-Entschlüsselung/Verarbeitung. Nur der einmalige Einrichtungs-Verbindungstest prüft zusätzlich die Rückantwort von ioBroker. Bei falschem Code erfolgt keine Aktualisierung in ioBroker; das Log meldet eine abgewiesene Nachricht. Diagnosewerte werden nur während des App-Prozesses gehalten.

Häufige Fehler:

| Fehler | Lösung |
| --- | --- |
| Keine Nachricht in communicate.request | Bot, Adapterinstanz, Nutzerfreigabe und Netzwerk prüfen. |
| Falscher Code / Integrität ungültig | Code exakt in beiden Menüs/Script setzen, Groß-/Kleinschreibung beachten. |
| Unbekannter Absender | name, telegramName und Direktchat-ID prüfen. |
| GPS UNKNOWN | Standortberechtigung, Messgenauigkeit, Uhrzeit und Heimatposition prüfen. |
| Keine WLAN-Namen | Standortdienst/Freigabe aktivieren; WLAN-Namen ggf. manuell hinzufügen. |
| Alte Version sichtbar | Aktuelle Workflow-Datei, erfolgreiches Artifact und App-Version kontrollieren. |

## 8. ioBroker-Datenpunkte

Keine zusätzlichen Datenpunkte gegenüber Script V1.0.0 nötig. Basis `0_userdata.0.PresenceCheck.persons.<Name>.`:

| ID | Typ | Bedeutung |
| --- | --- | --- |
| presence | String | Endstatus (App primär, UniFi nur Rückfall bei UNKNOWN). |
| home | Boolean | HOME |
| away | Boolean | AWAY nach Verzögerung |
| returning | Boolean | RETURNING |
| nearby | Boolean | NEARBY |
| wifi | String | Optionaler UniFi-Status; nicht der WLAN-Status des Smartphones. |
| gps | String | Historische ID: enthält jetzt den kombinierten App-Status aus GPS/Heim-WLAN. |
| lastSeen | String | Empfangszeit letzter akzeptierter App-Meldung (ISO UTC). |

Gesamtwerte unter `0_userdata.0.PresenceCheck.status.`: someoneHome, everyoneAway, someoneReturning, presenceUnknown.
 
App HOME, NEARBY, RETURNING und AWAY haben Vorrang. Bei fehlender, abgelaufener oder UNKNOWN-App-Meldung gilt ein verlässliches UniFi-HOME als positive Rückfallebene. UniFi allein setzt kein AWAY. Bei einer App-AWAY-Meldung gilt die 120-s-Verzögerung; kein UniFi-AWAY erforderlich. Eine unklare Anwesenheit bedeutet nicht Abwesenheit. Vorhandene UniFi-Aliase werden nur gelesen.

GPS-Fix: Genauigkeit maximal 100 m, bei Eingang maximal 2 Minuten alt, für lokale Auswertung maximal 6 Minuten alt. Keine Übernahme von Messungen vor Dienststart. An unscharfen Radiusgrenzen kann der letzte eindeutig gemessene Status maximal 90 Sekunden gehalten werden, ohne den ursprünglichen Zeitstempel zu erneuern; danach UNKNOWN. Der Fix bleibt maximal sechs Minuten gültig.

## 9. Datenschutz

GeoCheck wird freiwillig eingerichtet und betrieben. Koordinaten, Profilbilder, WLAN-Namen und Heimatadresse werden nicht per Telegram übertragen. Profilbilder und Einstellungen bleiben lokal. Nur der optionale bestätigte Geocoding-Abruf kann Koordinaten an den Android-Geocoding-Anbieter senden. Die verschlüsselte Präsenzmeldung enthält Personenkennung, Status, Zeitstempel und Erkennungsquelle. Metadaten des Telegram-Chats bleiben sichtbar. Mobilfunk-, Standort-, Telegram- und Android-Hintergrundbeschränkungen können die Überwachung unterbrechen. Ein kurzer gemeinsam genutzter Code und die Absender-/Direktchat-Prüfung ersetzen keine starke Sicherheitsauthentifizierung.

## 10. Versionshistorie

### V1.5.0 – Aktueller Entwicklungsstand

- Einheitliches helles Design mit blauem Akzent, abgerundeten Karten, Linien-Icons, blauen Abschnittsüberschriften, grünen Statusanzeigen und gemeinsamen Dialog-/Button-Stilen.
- Nach dem Vollbild-Intro und dem verpflichtenden Sicherheitshinweis expliziter Einrichtungsbildschirm mit „QR-Code scannen“ und „Einrichtung starten“. Kompakte Beispielanimation bleibt oberhalb sichtbar. QR-Import blendet API-ID, API-Hash und den Telegram-Weblink weiterhin aus.
- Sieben Einrichtungsseiten, Standortkontrolle, Verschlüsselung, Bot-Freigabe, animierter ioBroker-Test und Abschluss bleiben vollständig erhalten.
- Übersicht: Profil und groß dargestellter Status, farbige Statusanzeige, Heimatposition und Entfernungen standardmäßig eingeklappt, Steuerung ohne Klappmenü. Start grün, Stopp rot. „Testmeldung senden“ übermittelt weiterhin ausschließlich einen UNKNOWN-Teststatus.
- Alle sechs Drei-Punkte-Dialoge harmonisiert: Diagnose, Benachrichtigungen (alle bisherigen Optionen inkl. UNKNOWN), Heimnetzwerksuche, Nachrichtenverschlüsselung mit deutlichem Hinweis und Sichtbarkeitsschalter für die neue Eingabe, App-Sicherheit, Konfiguration teilen.
- Während der Überwachung sind Heimnetzwerk- und Verschlüsselungseinstellungen einsehbar, Änderungen bleiben gesperrt. Kein QR-Code-Export in andere Apps; es gibt eine Vergrößerungsfunktion und die bisherige 60-Sekunden-Autoausblendung.
- Unabhängig einstellbare App- und QR-Anzeigesperre (beide standardmäßig aktiv), bestehende Karenzzeit, sofortige Sperre beim Ausschalten des Displays und obligatorische Authentifizierung vor Änderung der Sicherheitseinstellungen.
- Unveränderte Kommunikation GEOCHECK1 und ioBroker-Script V1.2.1; keine zusätzlichen Datenpunkte. Kein Ersatz eines bereits funktionierenden V1.2.1-Scripts erforderlich.
- Lokale Kotlin-Kompilierung gegen Android-/Bibliotheks-Klassen, QR-JUnit-Tests und Node.js-Protokoll-/Release-Tests; GitHub-APK-Build und Sicht-/Praxistest auf Android noch erforderlich.

### V1.4.9 – Siebenstufiger Einrichtungsassistent

- Bildschirmfüllendes animiertes Intro mit Text-Overlay, 7 Sekunden je Textsequenz, verpflichtende Sicherheitsbestätigung und langsamerer Übergang in die Beispielanimation.
- Sieben getrennte Einrichtungsseiten: Profil, Kontodaten, Telegram-Anmeldung, Standort, Entfernungen, WLAN, Verschlüsselung.
- Direkter Telegram-Aufruf soweit unterstützt, kein zusätzlicher Code-einfügen-Button, Standortfreigabe auf Benutzeraktion und automatische Adresskontrolle.
- Strukturierte Bot- und ioBroker-Dialoge mit animiertem Verbindungstest und eigener Erfolgsillustration, Abbruchbestätigung bei WLAN und Verschlüsselung.
- Profil und Anwesenheitsstatus auf der Übersicht, eingeklappte Standort-/Radiusgruppen, feste Steuerung; zwei nebeneinander angeordnete Benachrichtigungsaktionen, deutlicher Verschlüsselungsstatus und App-Sicherheit vor QR-Teilen.
- Protokoll und ioBroker-Script V1.2.1 unverändert; erste vollständige APK- und Geräteprüfung noch offen.

### V1.4.8

- Verpflichtende Bestätigung „Ich habe verstanden“ am Ende des ersten Intros; Weiter-Button erst nach aktiver Auswahl freigeschaltet.
- Kein zeitgesteuertes Fortsetzen des Sicherheitshinweises. Überspringen führt zum Hinweis, nicht daran vorbei. Bei deaktivierten Animationen statische Bestätigung. Beim Beenden vor Bestätigung erscheint das Intro bei erneutem Start der Ersteinrichtung wieder.
- Lokale Bestätigung wird erst beim Weiter-Button gespeichert. Bereits eingerichtete Installationen müssen die Ersteinrichtung nicht wiederholen. Script V1.2.1 unverändert.

### V1.4.7

- Neue Reihenfolge im Drei-Punkte-Menü: Diagnose, Benachrichtigungen, Heimnetzwerksuche, Nachrichtenverschlüsselung, Konfiguration teilen; zusätzlich App-Sicherheit nach der Einrichtung.
- QR-Import: API-Daten und Link werden ausgeblendet; manuelle Einrichtung bleibt möglich.
- Einmaliges Vollbild-Intro mit animierten Texten, sichtbarem Sicherheitshinweis und Übergang in die kompakte, überarbeitete GeoCheck-Beispielanimation. Zonenbeschriftungen, Fußweg, Straße und Statuswechsel-Nachrichten.
- Keine App-Sperre im ersten Einrichtungsassistenten, danach einstellbare Karenzzeit und separate Authentifizierung für QR-Export und Sicherheitseinstellungen.
- Benachrichtigungsdialog: Systemaktion im festen Dialogfuß statt abgeschnittenem blauem Button.
- ioBroker Script V1.2.1, Datenpunkte und Auswertungslogik unverändert. APK-/Gerätetest offen.

### V1.4.6

- Einheitliche öffentliche GeoCheck-Namen für ZIP, Workflow, Artifact und APK; unveränderter Paketname sowie bisherige Datenpunkte.
- Klar gekennzeichnete Profilbild-Pflichtauswahl mit neutralen Avatar-Namen Alex und Robin sowie eigenem Foto.
- Komfortable Telegram-Codeeingabe: Telegram öffnen, selbst kopierten Code einfügen, erwartete Länge prüfen und ausdrücklich bestätigen.
- Standort-, Radien- und Adressbestätigung in einem eigenen Einrichtungsdialog; automatische Rückkehr nach Erfassung und Weiterleitung zum Heim-WLAN nach Bestätigung.
- Optionale Benachrichtigungen erst nach abgeschlossener Einrichtung und tatsächlichem Wechsel; erste Anwesenheitsbeobachtung still, Dienstanzeige generisch und standardmäßig lautlos.
- Verpflichtende Android-Authentifizierung vor App-Zugriff und QR-Konfigurationsexport, erneute Sperre beim Verlassen, QR-Schließung nach 60 Sekunden. Kein direktes ungeschütztes Stoppen aus der Dienstbenachrichtigung.
- Script V1.2.1 und Telegram-Protokoll unverändert; keine neuen ioBroker-Datenpunkte.
- Lokale Kotlin-Kompilierung gegen Android-API-Referenz und Bibliotheken, drei QR-Unit-Tests sowie ioBroker- und Quellcode-Prüfungen erfolgreich. Der vollständige Gradle-APK-Build und praktische Tests der Android-Authentifizierung, UI-Übergänge, Standort- und QR-Funktionen auf echten Geräten stehen noch aus.

### V1.4.5

- Buildfix für ZXing Android Embedded 4.3.0: nicht vorhandene Konstante `QR_CODE_TYPES` durch eine explizite QR-Code-Formatliste ersetzt.
- Scanner-Aufrufe getrennt, um die Java/Kotlin-API eindeutig anzusprechen.
- QR-Scanner bleibt auf QR-Codes beschränkt. Animation, Smart-Home-Beschriftung, Telegram-Protokoll, QR-Inhalt und Script V1.2.1 bleiben unverändert.

### V1.4.4

- ioBroker-Logo vollständig aus der App entfernt; neutrale Beschriftung „Smart Home“ am Haus und in der Beispielstatusanzeige.
- Bestehende Animation, QR-Einrichtung, Telegram-Übertragung und Script V1.2.1 bleiben technisch unverändert.
- Keine neuen ioBroker-Datenpunkte.

### V1.4.3

- Animierter Willkommensbildschirm mit lokalem Beispielszenario für Fußgänger, Auto, Haus und ioBroker-Anwesenheit.
- Wahl zwischen manueller Einrichtung und lokalem QR-Import.
- Drei-Punkte-Menü „Konfiguration teilen“; QR-Code ohne persönliche Anmeldedaten oder Verschlüsselungscode.
- Importprüfung mit ausdrücklicher Bestätigung und erneuter Einrichtungskontrolle.
- Ausschließlich Telegram; keine neuen Datenpunkte. Script V1.2.1 unverändert kompatibel.
- GitHub Actions führt zusätzlich QR-Konfigurations-Unit-Tests aus. Android-/Kamera-Praxistest offen.

### V1.4.2

- ioBroker-Script V1.2.1: verpflichtende, eindeutige positive Telegram-Direktchat-ID je Bewohner; Startabbruch bei fehlender oder fehlerhafter Konfiguration.
- Absendername und Direktchat-ID werden vor der Entschlüsselung geprüft. Gruppen, Kanäle und unbekannte Absender werden verworfen, ohne Antwort des Scripts.
- Die entschlüsselte Personenkennung muss zum bereits zugelassenen Direktchat gehören.
- Einrichtungsassistent um Bot-Freigabe erweitert (7 Schritte). Einmaliger erneuter Verbindungstest mit Script V1.2.1 erforderlich.
- README mit Telegram-Adapter-Freigabe und empfohlenen Sicherheitsoptionen; keine zusätzlichen ioBroker-Datenpunkte.
- Fortbestehende Einschränkung: Telegram-Adapter stellt Text und Chat-ID nicht atomar bereit. Keine alleinige Alarm-/Sicherheitssteuerung.

### V1.4.1

- Neues Drei-Punkte-Untermenü „Benachrichtigungen“ mit lokal gespeicherten, einzeln wählbaren Checkboxen.
- Telegram-, Bot-, GPS- und Heim-WLAN-Verbindungsänderungen sowie HOME, NEARBY, RETURNING, AWAY und UNKNOWN separat aktivierbar.
- Keine Wiederholungsbenachrichtigungen bei unverändertem Zustand; eigene Android-Kanäle für beide Kategorien.
- Einstellungen jederzeit anpassbar, keine Änderung des Nachrichtenprotokolls oder der ioBroker-Datenpunkte.
- ioBroker-Script V1.2.0 unverändert ausführbar; Kompatibilitätsangabe ergänzt.

### V1.4.0

- Sechsstufiger Einrichtungsassistent nach Telegram-Anmeldung: Berechtigungen, Akku, Heimatposition, Heimnetz, Code und Verbindungsprüfung.
- Einmalige verschlüsselte Rückantwort von ioBroker, mit zufälliger Prüf-ID und sicherem Direktchat-Ziel; keine Anwesenheitsänderung.
- ioBroker-Script V1.2.0; ältere verschlüsselte App-Meldungen bleiben kompatibel, keine neuen Datenpunkte.
- Häufigere GPS-Abfragen bei NEARBY, RETURNING und UNKNOWN; aktive Einzelabfragen bei GPS-Aussetzern.
- Intervall für Statusmeldungen bei neuen Fixes von 15 auf 5 Minuten reduziert; begrenzte Stabilisierung unscharfer Radiusgrenzen und zusätzliche Diagnose.
- Automatisierte Tests prüfen u. a. simulierte Rückantwort, falsche Codes, Chat-ID, Replay und unveränderte Datenpunkte. Android-/Telegram-Praxistests noch offen.

### V1.3.1

- Drei-Punkte-Menü auf der Standortseite pulsiert dezent orange, solange kein gültiger Verschlüsselungscode gespeichert ist.
- Bei deaktivierten Systemanimationen bleibt der orange Hinweis statisch.
- Der Menüeintrag zeigt „Code fehlt“, bis der Code gespeichert ist.
- Kompatibilitätstabelle und Scriptkopf ergänzt; ioBroker-Script V1.1.0 funktional unverändert.

### V1.3.0

- Drei-Punkte-Menü: Diagnose, Heimnetzwerke, Nachrichtenverschlüsselung.
- Heim-WLAN-Auswahl, mehrere SSIDs, aktuelles WLAN übernehmen und manuelle Eingabe.
- Ereignisbasierte WLAN-Erkennung, Kombination mit GPS auf dem Smartphone, zusätzliche WLAN-LED und Diagnose.
- Verbindlicher achtstelliger Code, lokal Keystore-geschützt; AES-256-GCM/PBKDF2 und verschlüsselte Testmeldung.
- ioBroker-Script V1.1.0 entschlüsselt und authentifiziert die Nachricht, lehnt Klartext standardmäßig ab und verwendet UniFi nur als positive Rückfallebene.
- Keine neuen ioBroker-Datenpunkte; historischer `gps`-Datenpunkt enthält kombinierten App-Status.
- Quellcode, GitHub-Workflow, README und automatischer Node.js-Test aktualisiert.

### V1.2.0

- Neutraler vorbelegter Benutzername `MaxMustermann`.
- Allgemeiner Botname-Platzhalter `@DeinGeoBot`.
- Profilbildauswahl bereits während der Ersteinrichtung erforderlich.
- Zwei integrierte Avatarbilder (männlich und weiblich) zur lokalen Auswahl.
- Eigenes Profilbild weiterhin über Android-Bildauswahl möglich.
- Bereits eingerichtete Benutzer, gespeicherte Namen und Botnamen werden bei kompatiblen Updates nicht überschrieben.

### V1.1.9 – Zwischenstand

- Neutrale Vorgabe für die Benutzerkennung statt eines persönlichen Namens.
- In V1.2.0 durch die konkrete Vorbelegung `MaxMustermann` ersetzt.

### V1.1.8

- Link zur offiziellen Telegram-Entwicklerseite `my.telegram.org` während der Einrichtung.
- Link nach erfolgreicher Einrichtung ausgeblendet; bei notwendiger Korrektur erneut zugänglich.

### V1.1.7

- Umbenennung der App von PresenceCheck in **GeoCheck**.
- Anpassung des App-Namens, der Seitentitel und der Dienstbenachrichtigung.
- Beibehaltung von Paketname, Telegram-Protokoll und ioBroker-Datenpunkten zur Kompatibilität.

### V1.1.6

- Grüne Schaltfläche zum Starten der Überwachung.
- Rote Schaltfläche zum Stoppen der Überwachung.
- Nicht verfügbare Schaltflächen bleiben grau.
- Eindeutige Beschriftung der Start-/Stopp-Funktion.

### V1.1.5

- Tatsächlich installierte App-Version im Kopfbereich beider Ansichten sichtbar.

### V1.1.4

- Neues Home-Radar-Logo mit blauem Haus, Erfassungsringen und grüner Statusmarkierung.
- Einheitliches App- und Kopfsymbol.

### V1.1.3

- Kompakte Verbindungsleiste nur noch mit Telegram, Bot und GPS.
- Überwachungsstatus in den App-Titel integriert.
- Diagnose über das Menü statt über eine zusätzliche Schaltfläche.
- Optionaler, nicht editierbarer Adresshinweis zur Heimatposition.
- Weitere Überarbeitung der Prüfung neuer Standortmessungen.

### V1.1.2

- Korrektur der GPS-Zeitstempelverarbeitung.
- Keine Verwendung zwischengespeicherter Messungen von vor dem Dienststart.
- Keine erneute Übertragung einer alten Messung mit künstlich aktualisiertem Messzeitpunkt.

### V1.1.1

- Separates Diagnose-Untermenü für GPS-Qualität, Messzeiten, Entfernungen und Nachrichtenversand.
- Anzeige der Telegram-Sendebestätigung getrennt vom ioBroker-Empfang.

### V1.1.0

- Überarbeitetes Android-Design mit separater Anmeldung und Standortübersicht.
- Schrittweise Freigabe der Anmeldefelder abhängig vom Telegram-Status.
- Deutsche Telefonnummernformate und Normalisierung der Landesvorwahl.
- Profilbildanzeige und Verbindungs-LEDs.
- Abfrage der notwendigen Android-Berechtigungen und Hinweise bei fehlenden Freigaben.
- Abhängigkeit der Schaltflächen vom Überwachungszustand.

### V1.0.0 – PresenceCheck

- Erste Android-Testversion zur GPS-gestützten Anwesenheitserkennung über Telegram/TDLib.
- Konfigurierbare Heimatposition und Entfernungsradien.
- Übertragung von `HOME`, `NEARBY`, `RETURNING`, `AWAY` und `UNKNOWN`.
- Statuswechsel und regelmäßige Statusmeldungen.
- ioBroker-Script V1.0.0 mit kombinierter GPS-/WLAN-Auswertung, Gültigkeitsprüfung, Abwesenheitsverzögerung und automatischer Datenpunkterstellung.

---

GeoCheck – private Anwesenheitserkennung für Android und ioBroker, ohne direkten Internetzugriff auf die ioBroker-Installation.
