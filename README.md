# Kochbuch

Rezeptsammlung als einzelne HTML-Datei. Läuft komplett im Browser, ohne Server und ohne Konto.

- **`kochbuch/index.html`**: die App. Rezepte anlegen, bearbeiten und nach jeder Zutat durchsuchen, Portionen umrechnen, Essensplan (geplante Gerichte mit einem Klick auf die Einkaufsliste), Einkaufsliste (nach Rezept oder Supermarkt-Reihenfolge), Vorrat mit Bestand, Mindest- und Maximalbestand, und ein Verlauf, wann was gegessen wurde.

Speicher, wahlweise:

- **Google Drive**: Ordner „Kochbuch“ im eigenen Drive, mit täglichem Backup. Die App nutzt nur die Berechtigung `drive.file` und sieht deshalb nur ihre eigenen Dateien. Ein zweites Google-Konto kann den freigegebenen Ordner über den Google Picker mitbenutzen.
- **Ordner auf dem Rechner** (Edge/Chrome, Ordner-API) oder **Browser-Speicher**.
- Export und Import als JSON-Datei.

**Google Kalender** (optional, mit Google Drive): Die App legt den Kalender „Essensplan“ an und gleicht ihn in beide Richtungen mit dem Plan ab. Geplante Rezepte werden Termine, und Termine aus diesem Kalender (neu, verschoben, gelöscht) landen im Plan. Berechtigung nur `calendar.app.created`, die App sieht also keine anderen Kalender. Der Abgleich läuft, solange die App offen ist, und nur mit dem eigenen Konto. Uhrzeit und Dauer der Termine sind einstellbar.

Ohne eigene Daten zeigt die App zwei Muster-Rezepte. Persönliche Daten (`kochbuch/data/`, Exporte, Backups) sind von Git ausgeschlossen.

[Datenschutz](datenschutz.html)
