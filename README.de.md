<img src="icon.png" width="96" height="96" alt="Reber-Symbol">

# Reber

**Reber – Your Privacy First and Lean Dashboard.** Eine Neuer-Tab-Seite für Firefox mit Uhr,
Suche, Wetter, Markdown-Notizen, Lesezeichen-Kacheln, Aufgaben aus Super Productivity und einem
Pomodoro-Timer. Sie braucht nicht mehr Ressourcen als eine statische HTML-Seite: kein
UI-Framework, keine Arbeit im Hintergrund, solange der Tab verborgen ist, keine Telemetrie.
Entwickelt von Enkiedu Development (Mesut Dalin), MIT-Lizenz.

Dieses Repository enthält nur die signierten Versionen. English: [README.md](README.md)

## Was Reber bietet

*Datenschutz zuerst. Schlank. Ganz nach deinem Geschmack. Mach es zu deinem.*

- Uhr mit Datum im Format deiner Sprache (lang, kurz oder numerisch) und ein Gruß zur
  Tageszeit: freundlich, nerdig, witzig oder motivierend, auf Wunsch mit deinem Namen.
- Suche mit den Suchmaschinen deines Firefox; Wetter von Open-Meteo, in schmalen Seitenleisten
  kompakt mit drei Tagen.
- Markdown-Notizen mit Papierkorb, der gelöschte Notizen 30 Tage aufhebt.
- Verknüpfungen mit Name und Symbol der Website: rund oder abgerundet eckig, Namen immer oder
  beim Überfahren, zentriert oder links bzw. rechts ausgerichtet.
- Aufgaben aus Super Productivity und ein Pomodoro-Timer; Hintergrundbilder von Wallhaven oder
  eigene Bilder.
- Layout: gleich breite Seitenleisten halten die Mitte mittig, der Abstand ist einstellbar und
  die Seite scrollt nie. Helles und dunkles Design, Deutsch und Englisch, Firefox Sync.

## Installieren

Reber braucht Firefox 140 (ESR) oder neuer unter Linux, Windows oder macOS.

1. Öffne [Reber auf addons.mozilla.org](https://addons.mozilla.org/firefox/addon/reber_dashboard/)
   und klicke auf **Zu Firefox hinzufügen**.
2. Mit **Hinzufügen** bestätigen. Einen neuen Tab öffnen. Fragt Firefox, ob die geänderte
   Neuer-Tab-Seite bleiben soll, **Änderungen beibehalten** wählen.

Updates kommen von selbst über addons.mozilla.org. Sofort prüfen: `about:addons` öffnen, auf
das Zahnrad klicken und **Auf Updates überprüfen** wählen.

Alternativ gibt es jede Version auch als signierte Datei `reber-X.Y.Z.xpi` auf der
[Download-Seite](https://github.com/enkiedu-org/reber-release/releases/latest): in ein
Firefox-Fenster ziehen. So vor Version 1.4.0 installierte Kopien wechseln mit ihrem nächsten
Update von selbst zu addons.mozilla.org.

## Super Productivity verbinden

Das Aufgaben-Widget spricht mit der lokalen REST-API der Desktop-App
[Super Productivity](https://super-productivity.com/) (SP), die dafür laufen muss. Nichts
verlässt deinen Computer: Reber spricht nur mit `http://127.0.0.1:3876`.

Jede SP-Version mit lokaler REST-API funktioniert. SP lehnt Anfragen mit der Herkunft (Origin)
einer Webseite ab; Reber entfernt die Herkunft nur aus seinen eigenen Anfragen an `127.0.0.1`
und `localhost`, Webseiten bleiben also abgewiesen. Deshalb fragt Firefox nach Zugriff auf
diese beiden Hosts; nach einem Update von einer älteren Version zeigt Reber einmal
**Zugriff erlauben** in der Aufgaben-Kachel.

So verbindest du:

1. In SP **Einstellungen → Sonstiges (Misc)** öffnen, **Enable local REST API** einschalten und
   den angezeigten **Access Token** kopieren.
2. In Reber auf das Zahnrad (**Einstellungen öffnen**) → **Super Productivity** klicken. Die
   Adresse `http://127.0.0.1:3876` lassen, den Token bei **Access Token** einfügen und
   **Verbindung testen** klicken. Reber meldet „Verbunden mit Super Productivity.“
3. **Bearbeitungsmodus** öffnen, im gewünschten Bereich auf das gestrichelte **+**-Feld klicken →
   **Aufgaben** wählen.

## Berechtigungen

| Berechtigung | Wofür |
|--------------|-------|
| `storage`, `unlimitedStorage` | Einstellungen, Notizen, Hintergrundbilder und Zwischenspeicher in deinem Firefox-Profil |
| `search` | listet deine installierten Suchmaschinen und sucht mit der gewählten |
| `alarms` | wöchentlicher Wechsel des Bildervorrats und Ende einer Pomodoro-Phase ohne Hintergrund-Timer |
| Host-Berechtigungen (unten) | Bildersuche und Bilder von Wallhaven laden; Super Productivity auf deinem Computer erreichen |
| `declarativeNetRequestWithHostAccess` | entfernt die Herkunft aus Rebers eigenen Anfragen an Super Productivity, sonst nichts |
| `notifications` (optional) | wird erfragt, wenn du Pomodoro-Benachrichtigungen einschaltest |
| Website-Zugriff `<all_urls>` (optional) | wird erfragt, wenn du eine Kachel hinzufügst, um einmal Name und Symbol der Website zu lesen |

Host-Berechtigungen im Manifest:

- `https://wallhaven.cc/*`
- `https://w.wallhaven.cc/*`
- `https://icons.duckduckgo.com/*` (der Symbol-Ersatz sendet keine CORS-Header)
- `http://127.0.0.1/*`, `http://localhost/*` (Super Productivity auf deinem Computer)
- `<all_urls>` (optional, siehe oben)

## Datenschutz: welche Hosts Reber wann kontaktiert

Reber sendet keine Telemetrie und hat keinen eigenen Server. Das Öffnen eines Tabs löst keine
Netzwerkanfrage aus, solange die Zwischenspeicher aktuell sind.

| Host | Zweck | Wann |
|------|-------|------|
| `127.0.0.1:3876` (Super Productivity auf deinem Computer) | Aufgaben lesen, anlegen, abhaken, Zeiterfassung | wenn ein Tab öffnet oder sichtbar wird und die Aufgabenliste veraltet ist, beim Aktualisieren, bei deinen Aktionen |
| `wallhaven.cc`, `w.wallhaven.cc` | Bildersuche und Bilder | wöchentlicher Wechsel des Vorrats und „Hintergrund jetzt wechseln“, wenn der Vorrat aufgebraucht ist |
| `api.open-meteo.com`, `geocoding-api.open-meteo.com` | Wetter und Ortssuche | höchstens einmal pro Stunde, solange ein Tab offen ist; Ortssuche in den Einstellungen |
| die Website einer Kachel | ihr Name und Symbol | einmal, wenn du eine Kachel hinzufügst oder ihre Adresse änderst, und nur mit Website-Zugriff |
| `cdn.jsdelivr.net` (dashboard-icons) | farbiges Logo, wenn die Website kein großes Symbol hat | einmal, wie oben |
| `icons.duckduckgo.com` | kleines Symbol als letzte Rückfallebene | einmal, wie oben |

Suchmaschinen werden erst kontaktiert, wenn du eine Suche abschickst, wie in Firefox selbst.

**Gespeicherte Daten.** Einstellungen, Notizen, Aufgaben-Zwischenspeicher und Hintergrundbilder
liegen unverschlüsselt in deinem Firefox-Profil, wie deine übrigen Browserdaten. Eine
Vollverschlüsselung der Festplatte deines Computers wird empfohlen. Firefox Sync verschlüsselt,
falls du es nutzt, Ende-zu-Ende. Der SP-Token wird nie synchronisiert
und ist nie Teil eines Exports.
