# GeoCheck

**Anwesenheitserkennung für dein Smart Home mit ioBroker**

GeoCheck erkennt mit deinem Android-Smartphone, ob du zu Hause, in der Nähe, auf dem Heimweg oder abwesend bist. Die App wertet Standort und Heim-WLAN aus und übermittelt den ermittelten Status verschlüsselt über Telegram an ioBroker.

Kostenlos, werbefrei und ohne Abonnement. Weder ein eigener MQTT-Broker noch eine Portfreigabe für ioBroker ist erforderlich.

| | |
| --- | --- |
| Android-App | V1.5.1 |
| Kompatibles ioBroker-Script | V1.2.1 |
| Betriebssystem | Android 8 oder neuer mit Google Play Services |
| Übertragung | Telegram-Direktchat mit einem Bot |
| Entwickler | peoples0815 |

> [!WARNING]
> GeoCheck ist für Komfortautomationen gedacht. Verwende die Anwendung **nicht für sicherheitsrelevante Steuerungen**, Alarmanlagen oder Zutrittskontrollen. GPS, WLAN, Telegram und ioBroker können ausfallen oder verzögerte bzw. unklare Informationen liefern. Eine unbekannte Position ist keine bestätigte Abwesenheit.

## Inhaltsverzeichnis

- [1. So funktioniert GeoCheck](#1-so-funktioniert-geocheck)
- [2. Download und Voraussetzungen](#2-download-und-voraussetzungen)
- [3. Telegram einrichten](#3-telegram-einrichten)
- [4. ioBroker einrichten](#4-iobroker-einrichten)
- [5. GeoCheck auf dem Smartphone einrichten](#5-geocheck-auf-dem-smartphone-einrichten)
- [6. GeoCheck im Alltag verwenden](#6-geocheck-im-alltag-verwenden)
- [7. Datenpunkte für Automationen](#7-datenpunkte-für-automationen)
- [8. Weitere Bewohner hinzufügen](#8-weitere-bewohner-hinzufügen)
- [9. Datenschutz und App-Sicherheit](#9-datenschutz-und-app-sicherheit)
- [10. Hilfe bei Problemen](#10-hilfe-bei-problemen)
- [11. Versionsübersicht](#11-versionsübersicht)

## 1. So funktioniert GeoCheck

![GeoCheck: Einrichtungswahl, Kontodaten, Hauptbildschirm und Projektinformationen](docs/screenshots/geocheck-einrichtung-uebersicht.png)

*Designvorschau der App im Handyformat. Die tatsächliche Darstellung kann je nach Android-Gerät und App-Version abweichen; dies sind keine auf einem Gerät aufgenommenen Screenshots.*

```mermaid
flowchart LR
    A["Smartphone: GPS + Heim-WLAN"] --> B["GeoCheck: Status ermitteln"]
    B --> C["Telegram: verschlüsselte Nachricht"]
    C --> D["ioBroker: Telegram-Adapter"]
    D --> E["GeoCheck-Script: Status auswerten"]
    E --> F["Datenpunkte für Komfortautomationen"]
```

GeoCheck unterscheidet fünf Status:

| Status | Bedeutung |
| --- | --- |
| 🟢 Zu Hause (HOME) | Das Smartphone befindet sich am Heimatort oder ist mit einem Heim-WLAN verbunden, sofern kein eindeutiger GPS-Widerspruch vorliegt. |
| 🔵 In der Nähe (NEARBY) | Das Smartphone befindet sich innerhalb des eingestellten Nahradius. |
| 🔵 Auf dem Heimweg (RETURNING) | Aus der Entfernung und Annäherung zum Heimatort wird ein möglicher Heimweg erkannt. |
| 🔴 Abwesend (AWAY) | Die Position ergibt einen eindeutigen Abwesenheitsstatus. |
| 🟠 Unbekannt (UNKNOWN) | Es liegen keine ausreichend zuverlässigen bzw. widerspruchsfreien Informationen vor. |

Die Standortauswertung findet auf dem Smartphone statt. GeoCheck übermittelt **keine laufenden GPS-Koordinaten** an Telegram oder ioBroker. Nachrichten enthalten insbesondere die Personenkennung, den ermittelten Status, einen Messzeitpunkt und die Erkennungsquelle.

Ein bloßer Verlust der WLAN-Verbindung setzt den Nutzer nicht auf abwesend. Ist optional eine UniFi-Anwesenheitserkennung vorhanden, kann das ioBroker-Script diese bei unbekanntem App-Status als positive Rückfallebene verwenden.

## 2. Download und Voraussetzungen

### Benötigte Komponenten

- Android-Smartphone mit Google Play Services und Internetzugang.
- Persönliches Telegram-Konto pro Bewohner.
- Ein gemeinsamer Telegram-Bot für den Haushalt.
- ioBroker mit **Telegram-Adapter** und **JavaScript-Adapter**.
- Die Android-App und das kompatible ioBroker-Script.
- Ein eigener achtstelliger Verschlüsselungscode für den Haushalt.

### Dateien herunterladen

| Datei | Verwendung |
| --- | --- |
| `GeoCheck.apk` | Android-App aus dem Bereich **Releases** dieses GitHub-Projekts herunterladen, sobald dort eine APK veröffentlicht ist. |
| [PresenceCheck-V1.2.1.txt](iobroker/PresenceCheck-V1.2.1.txt) | JavaScript für ioBroker herunterladen bzw. öffnen und vollständig kopieren. |

Wähle die APK aus der gewünschten veröffentlichten Version unter **Releases → Assets**. Ein ZIP mit Quellcode ist nicht die installierbare App. Solange keine APK unter Releases angeboten wird, steht noch keine fertige Version zum regulären Download bereit.

Öffne die APK auf dem Smartphone. Android kann die Freigabe zur Installation aus dieser Quelle verlangen. Erlaube die Installation nur für die vertrauenswürdige Datei und entziehe die Sonderfreigabe nach Bedarf wieder. Android Studio oder ein eigener Build sind nicht erforderlich.

## 3. Telegram einrichten

Diese Schritte sind nur einmal für den Haushalt erforderlich, sofern noch kein GeoCheck-Bot vorhanden ist. Jeder Bewohner benötigt zusätzlich sein persönliches Telegram-Konto.

### 3.1 Telegram-Bot erstellen

1. Öffne Telegram und suche den offiziellen [@BotFather](https://t.me/BotFather).
2. Sende den Befehl `/newbot`.
3. Vergib einen Anzeigenamen, beispielsweise **GeoCheck**.
4. Vergib einen freien Benutzernamen mit der Endung `bot`, beispielsweise `@MeinGeoCheckBot`.
5. Sichere den ausgegebenen **Bot-Token**. Er wird später in ioBroker eingetragen.
6. Öffne den neuen Bot aus der BotFather-Nachricht und tippe auf **Starten**.

**Kein Telegram-Kanal und keine Telegram-Gruppe erstellen.** Die App kommuniziert über den Direktchat jedes Bewohners mit demselben Bot.

### 3.2 Telegram API-ID und API-Hash beziehen

Diese Angaben benötigt die Android-App bei der erstmaligen manuellen Einrichtung. Bei einem QR-Import werden bereits konfigurierte API-Daten übernommen; dann kann dieser Schritt auf dem zusätzlichen Gerät entfallen.

1. Öffne [my.telegram.org](https://my.telegram.org/) im Browser. GeoCheck bietet im manuellen Einrichtungsassistenten ebenfalls einen Link dorthin.
2. Melde dich mit deiner Telegram-Telefonnummer im internationalen Format an, beispielsweise mit `+49` für Deutschland.
3. Bestätige die Anmeldung mit dem Telegram-Code.
4. Öffne **API development tools**.
5. Lege bei Bedarf eine Anwendung an, beispielsweise mit folgenden Angaben:
   - **App title:** GeoCheck
   - **Short name:** GeoCheckApp
   - **Platform:** Android
6. Notiere **api_id** und **api_hash** für die spätere App-Einrichtung.

| Angabe | Wo wird sie benötigt? |
| --- | --- |
| Bot-Token | ioBroker Telegram-Adapter |
| Botname (`@…bot`) | GeoCheck-App |
| API-ID und API-Hash | Persönliche Telegram-Anmeldung in der GeoCheck-App |
| Telegram-Anmeldecode / ggf. 2FA-Passwort | Persönliche Telegram-Anmeldung |
| Adapter-Passwort | Freigabe eines Bewohners beim ioBroker-Bot |
| Achtstelliger Nachrichtencode | GeoCheck-App und ioBroker-Script |

> [!IMPORTANT]
> Die Zugangsdaten sind vertraulich. Veröffentliche niemals Bot-Token, API-Hash, Anmeldecodes oder den Nachrichtencode in GitHub, in Screenshots oder in Supportanfragen. Bei einem versehentlich veröffentlichten Bot-Token solltest du ihn über BotFather widerrufen und erneuern.

Weitere Informationen: [Telegram API-ID](https://core.telegram.org/api/obtaining_api_id) · [Telegram-Bots](https://core.telegram.org/bots/features#botfather).

## 4. ioBroker einrichten

### 4.1 Telegram-Adapter konfigurieren

1. Installiere im ioBroker-Admin unter **Adapter** den Adapter **Telegram**, sofern er noch nicht vorhanden ist.
2. Lege unter **Instanzen** eine eigene Telegram-Instanz für GeoCheck an. Eine vorhandene separate GeoCheck-Instanz kann weiterverwendet werden.
3. Füge den Bot-Token aus BotFather in die Instanzkonfiguration ein.
4. Vergib ein starkes, eigenes **Adapter-Passwort**.
5. Verwende eine Polling-Verbindung, sodass keine eingehenden Internetverbindungen zu ioBroker erforderlich sind.
6. Verwende für die ausschließlich von GeoCheck genutzte Instanz folgende Sicherheitseinstellungen:

| Einstellung | Empfehlung |
| --- | --- |
| Speichere Nutzer-IDs zur Vermeidung erneuter Passwortabfrage | Aktiv |
| Neue Benutzer nicht akzeptieren | Während der Registrierung kurz deaktiviert, danach aktiv |
| Benutzername statt Vorname speichern | Aus, sofern der im Script verwendete Absendername der normale Vorname ist |
| Speichern der Mediendateien | Aus |
| Erlaube Zustandssteuerung | Aus |

7. Speichere die Einstellungen und starte die Instanz. Sie sollte verbunden sein.

Der Bot-Token gehört ausschließlich in die Adapterkonfiguration. Die App benötigt ihn nicht.

### 4.2 Bewohner für den Bot freigeben

Führe diese Schritte für jeden Bewohner einzeln aus:

1. Öffne mit dem persönlichen Telegram-Konto den GeoCheck-Bot und tippe auf **Starten** bzw. sende `/start`.
2. Sende `/password <Adapter-Passwort>`, wobei der Platzhalter das im Telegram-Adapter gesetzte Passwort bezeichnet.
3. Sende anschließend eine normale Nachricht wie `test`.
4. Öffne in ioBroker den Reiter **Objekte** und suche nach diesen beiden Datenpunkten. Ersetze die Instanznummer durch deine tatsächliche Telegram-Instanz:
   - `telegram.1.communicate.request`
   - `telegram.1.communicate.requestChatId`
5. Notiere den Namen in eckigen Klammern am Beginn der empfangenen Nachricht, z. B. bei `[Max Mustermann]test` den Namen `Max Mustermann`.
6. Notiere die **positive numerische Direktchat-ID** aus `requestChatId`. Verwende keine negative Gruppen- oder Kanal-ID.
7. Wenn alle Bewohner registriert sind, aktiviere im Adapter **Neue Benutzer nicht akzeptieren**.

Falls fremde Nutzer bereits gespeichert wurden, überprüfe und entferne deren Freigaben. Der Bot kann in Telegram grundsätzlich weiterhin von anderen Personen angeschrieben werden; die zulässige Verarbeitung wird durch die Adapter-Konfiguration und das Script begrenzt.

> [!NOTE]
> Die beiden Datenpunkte enthalten Nachricht und Chat-ID getrennt. Lies sie unmittelbar nach der Testnachricht des jeweiligen Bewohners aus, ohne gleichzeitig Nachrichten anderer Bewohner zu senden.

Detaillierte Informationen zum Adapter: [ioBroker.telegram](https://github.com/iobroker-community-adapters/ioBroker.telegram).

### 4.3 GeoCheck-Script installieren

1. Installiere den **JavaScript-Adapter**, falls noch nicht vorhanden.
2. Öffne im ioBroker-Admin den Bereich **Skripte**.
3. Erstelle ein neues JavaScript-Script mit dem Namen `GeoCheck`. Verwende kein Blockly-Script.
4. Öffne [PresenceCheck-V1.2.1.txt](iobroker/PresenceCheck-V1.2.1.txt) und kopiere den vollständigen Inhalt in das neue Script.
5. Passe die folgenden Einstellungen **im lokalen ioBroker-Script** an. Lasse den übrigen Code unverändert.

#### A. Verschlüsselungscode festlegen

Suche die Zeile:

```javascript
const MESSAGE_CODE = '';
```

Trage deinen eigenen zufälligen Code zwischen den Anführungszeichen ein. Er muss aus **genau acht druckbaren ASCII-Zeichen** ohne Leerzeichen bestehen, darunter mindestens ein Buchstabe, eine Zahl und ein Sonderzeichen. Groß- und Kleinschreibung beachten. Bei Anführungszeichen und Backslashes ist die JavaScript-Schreibweise zu beachten; am einfachsten nutzt du unkomplizierte Sonderzeichen wie `!`, `#` oder `-`.

Dieser Code muss später auf allen Smartphones des Haushalts identisch eingetragen werden. Veröffentliche ihn niemals online.

Für den regulären Betrieb:

```javascript
const TEST_MODE = false;
const logLevel = 1;
const ALLOW_LEGACY_PLAINTEXT = false;
```

#### B. Telegram-Instanz eintragen

```javascript
const sensors = {
    telegram: 'telegram.1.communicate.request',
    telegramChat: 'telegram.1.communicate.requestChatId'
};
```

Ersetze in beiden Zeilen die `1` durch die Instanznummer deines GeoCheck-Telegram-Adapters. Beide Datenpunkte müssen zur gleichen Instanz gehören.

#### C. Bewohner eintragen

Das Beispiel zeigt eine Person ohne UniFi-Anbindung:

```javascript
const personConfig = [
    {
        name:         'MaxMustermann',
        telegramName: 'Max Mustermann',
        telegramID:   '', // Hier die positive, persönliche Direktchat-ID eintragen
        availableID:  null,
        lastSeenID:   null,
        healthID:     null
    },
];
```

| Feld | Was muss eingetragen werden? |
| --- | --- |
| `name` | Die exakt gleiche, eindeutige Personenkennung wie später in der App. Erlaubt sind Buchstaben A–Z/a–z, Zahlen, Unterstriche und Bindestriche. Keine Leerzeichen. |
| `telegramName` | Der in Schritt 4.2 tatsächlich ermittelte Name zwischen eckigen Klammern. |
| `telegramID` | Die persönliche positive Direktchat-ID. Das Feld darf nicht leer bleiben; jede Person braucht eine eigene ID. |
| `availableID`, `lastSeenID`, `healthID` | Optional vorhandene UniFi-Datenpunkte; ohne UniFi alle drei auf `null` setzen. |

Für weitere Bewohner ein weiteres Personenobjekt in `personConfig` ergänzen. Gemeinsamer Bot, gemeinsamer Nachrichtencode, aber eigene Personenkennung und Telegram-Direktchat-ID pro Bewohner.

#### D. Script starten

Speichere das Script und aktiviere es. Im ioBroker-Log sollte eine Meldung erscheinen:

```text
GeoCheck Script V1.2.1 gestartet, Testmodus: false
```

Die benötigten Ergebnisdatenpunkte legt das Script selbst an. Starte keine zweite Script-Instanz mit denselben Datenpunkten. Wenn bereits ein GeoCheck-Script vorhanden ist, sichere deine individuellen Einstellungen und ersetze bei Bedarf das alte Script statt beide parallel laufen zu lassen.

## 5. GeoCheck auf dem Smartphone einrichten

Starte die installierte GeoCheck-App. Lies den Sicherheitshinweis, setze die Checkbox **Ich habe verstanden** und wähle **Weiter zur Einrichtung**.

### 5.1 Einrichtungsmethode wählen

| Manuelle Einrichtung | Konfiguration importieren (QR-Code) |
| --- | --- |
| Für das erste Smartphone im Haushalt | Für zusätzliche Smartphones mit bereits eingerichteter Haushaltskonfiguration |
| Bot und Telegram-API-Daten selbst eintragen | Haushaltsdaten per QR-Code übernehmen |

Die folgenden Schritte gelten für die manuelle Einrichtung. Beim QR-Import werden die bereits übernommenen Einstellungen zur Kontrolle verwendet und nicht benötigte API-Eingabefelder ausgeblendet.

### 5.2 Einrichtungsassistent – sieben Schritte

| Schritt | Anleitung |
| --- | --- |
| **1. Profil erstellen** | Einen der vorhandenen Avatare oder ein eigenes Profilbild auswählen. |
| **2. Kontodaten** | Die in ioBroker eingetragene Personenkennung, den Botnamen und – bei manueller Einrichtung – API-ID und API-Hash eintragen. **Mit Telegram verbinden** wählen. |
| **3. Telegram-Anmeldung** | Telefonnummer eingeben und Code anfordern. Den Anmeldecode in Telegram ablesen und in GeoCheck bestätigen. Falls Telegram eine Zwei-Faktor-Bestätigung oder zusätzliche Angaben verlangt, den angezeigten Anweisungen folgen. |
| **4. Standort** | Heimatkoordinaten manuell eingeben oder **Aktuellen Standort übernehmen** wählen. Bei Nutzung des aktuellen Standortes an der gewünschten Heimatposition aufhalten und den präzisen Standort erlauben. Die ermittelte Adresse dient zur Kontrolle. |
| **5. Entfernungseinstellungen** | Heimradius, Nahradius und äußeren Radius in Metern einstellen. Beispielwerte: 150 m, 1.000 m und 10.000 m. Die Werte müssen aufsteigend sein. Der Heimradius beträgt mindestens 100 m; der äußere Radius maximal 100.000 m. |
| **6. Einrichtung Netzwerke** | Aktuelles WLAN übernehmen, ein verfügbares WLAN auswählen oder den exakten WLAN-Namen (SSID) manuell hinzufügen. Mehrere Heimnetze sind möglich. **Speichern** oder bewusst **Nur GPS – kein WLAN** wählen. Ein WLAN-Passwort ist nicht erforderlich. |
| **7. Verschlüsselung** | Den identischen achtstelligen Nachrichtencode aus dem ioBroker-Script eintragen und speichern. |

Der **Heimweg** wird anhand der Annäherung geschätzt; der äußere Radius allein macht einen Nutzer nicht automatisch zum Heimkehrer.

### 5.3 Berechtigungen bestätigen

Erlaube den präzisen Standort und die von GeoCheck benötigten Android-Benachrichtigungen. Prüfe bei Bedarf in den Android-App-Einstellungen die Akkuoptimierung und erlaube die Hintergrundaktivität möglichst uneingeschränkt.

Die Kamera wird nur für einen QR-Code-Import benötigt. Das eigene Profilbild wählst du über die Android-Datei-/Fotoauswahl. Erteile nur die benötigten Freigaben. Die App benötigt kein WLAN-Passwort.

### 5.4 Bot-Freigabe und ioBroker-Verbindung testen

1. Bestätige im Dialog **Bot-Freigabe**, dass du den Bewohner wie in Schritt 4.2 freigegeben hast.
2. Wähle im nächsten Dialog **Verbindung testen**.
3. Warte auf die verschlüsselte Rückantwort von ioBroker. Der Test kann bis zu 60 Sekunden dauern.
4. Wenn der Test erfolgreich ist, erscheint **Einrichtung abgeschlossen**. Wähle **Fertig**.

Der Test bestätigt unter anderem die Erreichbarkeit des Scripts, die Verschlüsselung, die Personenkennung und die benötigten Datenpunkte. Er verändert die Anwesenheitszustände nicht und garantiert keinen gültigen GPS-Fix oder zukünftigen Nachrichteneingang.

Bei einem Fehler prüfe die Telegram-Instanz, den Code, den Absendernamen, die Direktchat-ID, `TEST_MODE = false` und die Script-Version. Wiederhole danach den Test.

### 5.5 Überwachung starten

Nach erfolgreicher Einrichtung wird die Schaltfläche **Überwachung starten** freigeschaltet. Tippe auf die grüne Schaltfläche.

Sobald die Überwachung läuft, erscheint **Standortüberwachung – aktiv**. Die App zeigt den aktuellen Status und die vier Verbindungsanzeigen an.

## 6. GeoCheck im Alltag verwenden

Auf dem Hauptbildschirm siehst du dein Profilbild, deinen Namen, den aktuellen Anwesenheitsstatus und die Steuerung. Heimatposition und Entfernungen lassen sich aufklappen. Die Überwachung kann über die rote Schaltfläche **Überwachung stoppen** beendet werden.

![GeoCheck-Designvorschau: Drei-Punkte-Menü, Benachrichtigungen, Verschlüsselung und App-Sicherheit](docs/screenshots/geocheck-einstellungen.png)

*Designvorschau der Einstellungen, keine echten Geräte-Screenshots.*

### Drei-Punkte-Menü

| Menüpunkt | Funktion |
| --- | --- |
| **Diagnose** | Telegram- und Bot-Verbindung, GPS-Qualität, WLAN, letzter Messzeitpunkt, Entfernung und Nachrichtenversand prüfen. |
| **Benachrichtigungen** | Meldungen zu Telegram, Bot, GPS, WLAN und den fünf Anwesenheitsstatus einzeln aktivieren oder deaktivieren. Standardmäßig sind die optionalen Meldungen ausgeschaltet. |
| **Heimnetzwerksuche** | Weitere Heim-WLANs hinzufügen, entfernen oder nur GPS verwenden. |
| **Nachrichtenverschlüsselung** | Den gespeicherten Code-Status prüfen bzw. einen neuen Code eingeben. Der vorhandene Code wird nicht im Klartext angezeigt. |
| **App-Sicherheit** | App-Sperre, Sperrzeit und separate Authentifizierung für die QR-Konfiguration einstellen. |
| **Konfiguration teilen** | Einen Haushalts-QR-Code für ein zusätzliches Gerät anzeigen. |
| **Über GeoCheck** | App-Version, kompatibles Script, Entwickler- und Projektinformationen. |

Heimatposition, Radien, Heim-WLAN und Nachrichtencode können bei gestoppter Überwachung geändert werden. Telegram-Abmeldung und die Testmeldung sind bei laufender Überwachung ebenfalls gesperrt. Die Diagnose und die optionalen Benachrichtigungen können während der Überwachung verwendet werden.

![GeoCheck-Designvorschau: Diagnose, Heimnetzwerksuche und Konfiguration teilen](docs/screenshots/geocheck-diagnose-netzwerk-qr.png)

*Die dargestellten Statuswerte und der QR-Code sind Beispiele. Verwende nur den auf deinem eingerichteten Gerät erzeugten QR-Code.*

### Hinweise für den laufenden Betrieb

- Die App nutzt GPS und tatsächliche Heim-WLAN-Verbindungen; sichtbare WLANs allein reichen nicht aus.
- Bei schlechter Standortgenauigkeit, widersprüchlichen Quellen oder fehlenden Informationen kann der Status **Unbekannt** erscheinen.
- Telegram bestätigt normale Nachrichten lediglich bis zum Telegram-Dienst. Das ist keine dauerhafte Empfangsbestätigung von ioBroker.
- Während der Überwachung benötigt Android eine laufende Standortdienst-Benachrichtigung, auch wenn alle optionalen Ereignismeldungen ausgeschaltet sind.
- Nach einem Neustart des Smartphones muss die Überwachung wieder gestartet werden.
- Ein Wechsel auf einen neuen Nachrichtencode oder eine neue Telegram-Anmeldung kann eine erneute Verbindungsprüfung erfordern.

## 7. Datenpunkte für Automationen

Die Datenpunkte befinden sich nach erfolgreichem Scriptstart im ioBroker unter:

`0_userdata.0.PresenceCheck.persons.<Name>.`

Beispiel für `MaxMustermann`: `0_userdata.0.PresenceCheck.persons.MaxMustermann.home`.

| Datenpunkt | Typ | Bedeutung |
| --- | --- | --- |
| `presence` | String | Kombinierter Endstatus: HOME, NEARBY, RETURNING, AWAY oder UNKNOWN |
| `home` | Boolean | Person ist zu Hause |
| `nearby` | Boolean | Person ist in der Nähe |
| `returning` | Boolean | Person ist auf dem Heimweg |
| `away` | Boolean | Person ist ausdrücklich abwesend (standardmäßig nach 120 Sekunden Verzögerung) |
| `gps` | String | Letzter ermittelter App-Status aus GPS bzw. Heim-WLAN |
| `wifi` | String | Status der optionalen UniFi-Quelle, nicht das direkte App-Heim-WLAN |
| `lastSeen` | String | Empfangszeit der letzten akzeptierten App-Meldung |

Unter `0_userdata.0.PresenceCheck.status.` findest du zusätzlich die Haushaltswerte:

| Datenpunkt | Bedeutung |
| --- | --- |
| `someoneHome` | Mindestens eine Person ist zu Hause |
| `everyoneAway` | Alle eingetragenen Personen sind ausdrücklich abwesend |
| `someoneReturning` | Mindestens eine Person ist auf dem Heimweg |
| `presenceUnknown` | Mindestens eine Person hat einen unbekannten Status |

Nutze beispielsweise `home` oder `someoneHome` für Komfortbeleuchtung oder Heizungsprofile, ohne diese Daten als alleinige Sicherheitsentscheidung zu verwenden. **UNKNOWN darf nicht wie AWAY behandelt werden.** UniFi-HOME kann bei unklarem App-Status als positive Rückfallebene dienen.

## 8. Weitere Bewohner hinzufügen

1. Ergänze im ioBroker-Script ein Objekt für die neue Person; verwende eine eigene Kennung und echte Direktchat-ID.
2. Lasse im Telegram-Adapter neue Benutzer vorübergehend zu, registriere den Bewohner wie in Abschnitt 4.2 und aktiviere die Sperre anschließend wieder.
3. Öffne auf einem bereits eingerichteten Smartphone **⋮ → Konfiguration teilen**. Bestätige die Geräteauthentifizierung, wenn der standardmäßig aktivierte QR-Schutz eingeschaltet ist.
4. Starte GeoCheck auf dem zusätzlichen Smartphone, bestätige den Sicherheitshinweis und wähle **Konfiguration importieren → QR-Code scannen**.
5. Scanne den angezeigten QR-Code und bestätige die Übernahme.
6. Wähle auf dem neuen Gerät ein eigenes Profilbild und eine eigene Personenkennung, melde dich mit dem persönlichen Telegram-Konto an und bestätige die übernommenen Haushaltsdaten.
7. Gib den gemeinsamen Nachrichtencode separat ein. Schließe die Bot-Freigabe und den ioBroker-Verbindungstest ab.
8. Starte die Überwachung.

Der QR-Code überträgt Botname, API-ID, API-Hash, Heimatkoordinaten, Radien und Heim-WLAN-Namen. Er enthält **keine** persönliche Telegram-Sitzung, keine Telefonnummer, keine Passwörter, kein Profilbild und keinen Nachrichtencode. Er ist vertraulich, nicht selbst verschlüsselt und nur persönlich mit vertrauenswürdigen Haushaltsmitgliedern zu teilen.

## 9. Datenschutz und App-Sicherheit

- Standortkoordinaten und WLAN-Namen für die laufende Anwesenheitserkennung werden lokal ausgewertet. Für die Adressanzeige bei der Heimatposition kann Androids Geocoding-Dienst Koordinaten an einen externen Anbieter senden.
- Der persönliche Telegram-Direktchat transportiert verschlüsselte GeoCheck-Nachrichten. Telegram kann Kommunikationsmetadaten wie Absender, Empfänger und Zeitpunkt erkennen. Der achtstellige Code ist begrenzt sicher; wähle ihn zufällig und halte ihn privat. Die Nachrichtenverschlüsselung ersetzt keine sicherheitskritische Zugangskontrolle.
- Unter **⋮ → App-Sicherheit** sind App-Schutz und QR-Schutz standardmäßig aktiviert. Je nach Android-Version und Gerät können Fingerabdruck, sichere Biometrie, PIN, Muster oder Passwort verwendet werden.
- Die App-Sperre kann mit einer Karenzzeit eingestellt werden (Standard zwei Minuten); beim Ausschalten des Displays kann eine sofortige Sperre erfolgen. Änderungen an der App-Sicherheit erfordern immer eine separate Geräteauthentifizierung.
- Der QR-Code wird nach 60 Sekunden oder beim Wechsel in den Hintergrund geschlossen. Bewahre ihn nicht in öffentlichen Screenshots auf.
- Alle Bewohner müssen wissen und einverstanden sein, dass ihr Anwesenheitsstatus an das gemeinsame Smart Home übermittelt wird. Installiere GeoCheck nicht heimlich auf fremden Geräten.

## 10. Hilfe bei Problemen

| Problem | Was kann ich tun? |
| --- | --- |
| Kein Telegram-Anmeldecode | Telefonnummer im internationalen Format prüfen, normale Telegram-App öffnen und auf den angezeigten Anmeldeschritt achten. Keine wiederholten Anfragen in kurzer Folge. |
| Telegram verbunden, Bot nicht gefunden | Exakten Bot-Benutzernamen einschließlich korrekter Endung prüfen; Bot im Direktchat starten. |
| Keine Nachricht in ioBroker | Telegram-Adapter, Instanznummer, Internetverbindung, Bot-Token und Benutzerfreigabe prüfen. |
| „Unbekannte Person oder Absender“ im Log | `name`, `telegramName` und persönliche `telegramID` mit der tatsächlichen Nachricht und Chat-ID vergleichen. |
| Verbindungstest nicht erfolgreich | Script V1.2.1, korrekten Nachrichtencode, Gerätezeit, Datenpunkte und `TEST_MODE = false` prüfen. |
| GPS meldet UNKNOWN | Präzisen Standort erlauben, GPS aktivieren, Messgenauigkeit und Heimatkoordinaten kontrollieren. |
| WLAN wird nicht erkannt | Standortfreigabe und Standortdienst kontrollieren, exakten WLAN-Namen manuell hinterlegen. |
| Status aktualisiert sich bei gesperrtem Handy nicht | Laufende Überwachung, Android-Akkuoptimierung, Standortfreigabe, Verbindung und Diagnose prüfen. |
| Start-Schaltfläche ist deaktiviert | Einrichtung abschließen, Berechtigungen gewähren, Bot und ioBroker-Verbindung bestätigen. |
| Beim Update meldet Android einen Signaturfehler | Prüfe, ob die APK vom gleichen vertrauenswürdigen Anbieter und mit derselben Signatur erstellt wurde. Nicht vorschnell deinstallieren, da lokale Konfiguration, Code und Telegram-Sitzung verloren gehen können. |

Bei Bedarf kannst du bei gestoppter Überwachung **Testmeldung senden** auswählen. Sie sendet einen UNKNOWN-Teststatus; dadurch können sich die normalen ioBroker-Anwesenheitsdatenpunkte ändern. Prüfe daher vorher, ob deine Komfortautomationen darauf reagieren. Der einmalige ioBroker-Verbindungstest ist dagegen ohne Änderung der Anwesenheitszustände vorgesehen.

Wenn du ein Problem melden möchtest, öffne auf GitHub den Bereich **Issues**. Gib dabei die App-Version, Script-Version, Android-Version und eine kurze Problembeschreibung an. Entferne aus Log-Auszügen und Bildern unbedingt personenbezogene Informationen, Zugangsdaten, Standortkoordinaten und QR-Codes.

## 11. Versionsübersicht

| GeoCheck | ioBroker-Script | Funktionen für Anwender |
| --- | --- | --- |
| V1.5.1 | V1.2.1 | Projektinformationen unter „Über GeoCheck“; alle Funktionen der V1.5.0 |
| V1.5.0 | V1.2.1 | Einheitliche Bedienoberfläche, QR-Einrichtungswahl, einstellbare App- und QR-Sicherheit |
| V1.4.9 | V1.2.1 | Siebenstufiger Einrichtungsassistent, Heimatposition und Radiusgruppen |
| V1.4.2–V1.4.8 | V1.2.1 | QR-Konfiguration, Benachrichtigungen, ioBroker-Verbindungstest und App-Sicherheit je nach Version |
| V1.4.0–V1.4.1 | V1.2.0 oder V1.2.1 | ioBroker-Verbindungstest und Benachrichtigungen je nach Version |
| V1.3.x | V1.1.0–V1.2.1 | Verschlüsselte Statusübertragung und Heim-WLAN-Erkennung |

Für eine neue Einrichtung empfiehlt sich immer die zur veröffentlichten App passende Script-Version. Bei einem Update von V1.5.0 auf V1.5.1 kann das bestehende Script V1.2.1 unverändert weiterverwendet werden.

---

**GeoCheck – Dein Standort. Dein Smart Home.**

Entwickler: **peoples0815** · © 2026 peoples0815

Ein unabhängiges, kostenloses Projekt für die Hausautomation, kein offizielles Produkt von Telegram oder ioBroker. Für die Nutzung und Weitergabe gelten die im Repository veröffentlichten Lizenzbedingungen, sofern eine Lizenz vorhanden ist. Drittanbieterbibliotheken behalten ihre jeweiligen Lizenzbedingungen.
