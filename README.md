# Kochbuch

Rezeptsammlung als einzelne HTML-Datei. Läuft komplett im Browser, ohne Server und ohne Konto.

- **`kochbuch/index.html`**: die App. Rezepte nach jeder Zutat durchsuchen, Portionen umrechnen, Essensplan, Einkaufsliste (nach Rezept oder Supermarkt-Reihenfolge) und ein Verlauf, wann was gegessen wurde.

Speicher, wahlweise:

- **Google Drive**: Ordner „Kochbuch“ im eigenen Drive, mit täglichem Backup. Die App nutzt nur die Berechtigung `drive.file` und sieht deshalb nur ihre eigenen Dateien. Ein zweites Google-Konto kann den freigegebenen Ordner über den Google Picker mitbenutzen.
- **Ordner auf dem Rechner** (Edge/Chrome, Ordner-API) oder **Browser-Speicher**.
- Export und Import als JSON-Datei.

Ohne eigene Daten zeigt die App zwei Muster-Rezepte. Persönliche Daten (`kochbuch/data/`, Exporte, Backups) sind von Git ausgeschlossen.

[Datenschutz](datenschutz.html)
