<img src="icon.png" width="96" height="96" alt="Reber-Symbol">

# Reber

**Reber – Your Privacy First and Lean Dashboard.** Eine Neuer-Tab-Seite für Firefox mit Uhr,
Suche, Wetter, Markdown-Notizen, Lesezeichen-Kacheln, Aufgaben aus Super Productivity und einem
Pomodoro-Timer. Sie braucht nicht mehr Ressourcen als eine statische HTML-Seite: kein
UI-Framework, keine Arbeit im Hintergrund, solange der Tab verborgen ist, keine Telemetrie.
Entwickelt von Mesut Dalin, MIT-Lizenz.

Dieses Repository enthält nur die signierten Versionen. English: [README.md](README.md)

## Installieren

Reber braucht Firefox 140 (ESR) oder neuer unter Linux, Windows oder macOS. Die Erweiterung ist
von Mozilla signiert, aber nicht auf addons.mozilla.org gelistet; du installierst sie von der öffentlichen
Download-Seite.

1. Öffne die [neueste Version](https://github.com/enkiedu-org/reber-release/releases/latest) und lade
   `reber-X.Y.Z.xpi` herunter.
2. Ziehe die Datei in ein Firefox-Fenster. Alternativ: `about:addons` öffnen, auf das
   Zahnrad klicken, **Add-on aus Datei installieren…** wählen und die Datei auswählen.
3. Mit **Hinzufügen** bestätigen. Einen neuen Tab öffnen. Fragt Firefox, ob die geänderte
   Neuer-Tab-Seite bleiben soll, **Änderungen beibehalten** wählen.

Updates kommen von selbst: Firefox prüft regelmäßig die neueste Version. Sofort prüfen:
`about:addons` öffnen, auf das Zahnrad klicken und **Auf Updates überprüfen** wählen.

## Super Productivity verbinden

Das Aufgaben-Widget spricht mit der lokalen REST-API der Desktop-App
[Super Productivity](https://super-productivity.com/) (SP), die dafür laufen muss. Nichts
verlässt deinen Computer: Reber spricht nur mit `http://127.0.0.1:3876`.

> **Zurzeit braucht SP eine kleine Änderung.** SP lehnt jede Anfrage ab, die von einer
> Browser-Erweiterung kommt; eine Korrektur ist beim SP-Projekt vorgeschlagen. Bis eine
> SP-Version sie enthält, meldet Reber „Super Productivity antwortet, lehnt Reber aber ab“;
> alles andere in Reber funktioniert ohne SP.

Mit einer SP-Version, die die Änderung enthält:

1. In SP **Einstellungen → Sonstiges (Misc)** öffnen, **Enable local REST API** einschalten und
   den angezeigten **Access Token** kopieren.
2. In Reber auf das Zahnrad (**Einstellungen öffnen**) → **Super Productivity** klicken. Die
   Adresse `http://127.0.0.1:3876` lassen, den Token bei **Access Token** einfügen und
   **Verbindung testen** klicken. Reber meldet „Verbunden mit Super Productivity.“
3. **Bearbeitungsmodus** → **Widget hinzufügen** → **Aufgaben** wählen und das Widget platzieren.

## Unsplash-Schlüssel holen (optional)

Hintergrundbilder kommen standardmäßig von Wallhaven, das keinen Schlüssel braucht. Für
Unsplash:

1. Bei [unsplash.com/developers](https://unsplash.com/developers) anmelden und
   **Your apps → New Application** klicken.
2. Den API-Bedingungen zustimmen, der Anwendung einen Namen geben (etwa „Reber für mich“) und
   sie anlegen.
3. Den **Access Key** auf der Seite der Anwendung kopieren (nicht den Secret Key).
4. In Reber Einstellungen → **Hintergrund** öffnen, **Quelle** auf
   **Unsplash (eigener Schlüssel)** stellen und den Schlüssel bei
   **Unsplash-Zugriffsschlüssel** einfügen.

Eine neue Anwendung läuft im Demo-Modus mit 50 Anfragen pro Stunde; Reber braucht wenige pro
Woche. Der Schlüssel bleibt auf diesem Computer: Er wird nie synchronisiert oder exportiert.

## Berechtigungen

| Berechtigung | Wofür |
|--------------|-------|
| `storage`, `unlimitedStorage` | Einstellungen, Notizen, Hintergrundbilder und Zwischenspeicher in deinem Firefox-Profil |
| `search` | listet deine installierten Suchmaschinen und sucht mit der gewählten |
| `alarms` | wöchentlicher Wechsel des Bildervorrats und Ende einer Pomodoro-Phase ohne Hintergrund-Timer |
| Host-Berechtigungen (unten) | Bildersuche und Bilder von Wallhaven und Unsplash laden |
| `notifications` (optional) | wird erfragt, wenn du Pomodoro-Benachrichtigungen einschaltest |
| Website-Zugriff `<all_urls>` (optional) | wird erfragt, wenn du eine Kachel hinzufügst, um einmal Name und Symbol der Website zu lesen |

Host-Berechtigungen im Manifest:

- `https://wallhaven.cc/*`
- `https://w.wallhaven.cc/*`
- `https://api.unsplash.com/*`
- `https://images.unsplash.com/*`
- `https://icons.duckduckgo.com/*` (der Symbol-Ersatz sendet keine CORS-Header)
- `<all_urls>` (optional, siehe oben)

## Datenschutz: welche Hosts Reber wann kontaktiert

Reber sendet keine Telemetrie und hat keinen eigenen Server. Das Öffnen eines Tabs löst keine
Netzwerkanfrage aus, solange die Zwischenspeicher aktuell sind.

| Host | Zweck | Wann |
|------|-------|------|
| `127.0.0.1:3876` (Super Productivity auf deinem Computer) | Aufgaben lesen, anlegen, abhaken, Zeiterfassung | wenn ein Tab öffnet oder sichtbar wird und die Aufgabenliste veraltet ist, beim Aktualisieren, bei deinen Aktionen |
| `wallhaven.cc`, `w.wallhaven.cc` | Bildersuche und Bilder | wöchentlicher Wechsel des Vorrats und „Hintergrund jetzt wechseln“, wenn der Vorrat aufgebraucht ist |
| `api.unsplash.com`, `images.unsplash.com` | dasselbe, nur wenn du Unsplash gewählt hast | wie Wallhaven; der Download-Zähler von Unsplash wird aufgerufen, wie dessen Bedingungen es verlangen |
| `api.open-meteo.com`, `geocoding-api.open-meteo.com` | Wetter und Ortssuche | höchstens einmal pro Stunde, solange ein Tab offen ist; Ortssuche in den Einstellungen |
| die Website einer Kachel | ihr Name und Symbol | einmal, wenn du eine Kachel hinzufügst oder ihre Adresse änderst, und nur mit Website-Zugriff |
| `cdn.jsdelivr.net` (dashboard-icons) | farbiges Logo, wenn die Website kein großes Symbol hat | einmal, wie oben |
| `icons.duckduckgo.com` | kleines Symbol als letzte Rückfallebene | einmal, wie oben |

Suchmaschinen werden erst kontaktiert, wenn du eine Suche abschickst, wie in Firefox selbst.

**Gespeicherte Daten.** Einstellungen, Notizen, Aufgaben-Zwischenspeicher und Hintergrundbilder
liegen unverschlüsselt in deinem Firefox-Profil, wie deine übrigen Browserdaten. Eine
Vollverschlüsselung der Festplatte deines Computers wird empfohlen. Firefox Sync verschlüsselt,
falls du es nutzt, Ende-zu-Ende. Der SP-Token und der Unsplash-Schlüssel werden nie
synchronisiert und sind nie Teil eines Exports.
