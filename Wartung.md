## anzahlStrecken, anzahlFahrer und Strecke neu berechnen lassen
- in Realtime Database Rules root/.validate auf false setzen
- Backup
- Backup kopieren, alle errechneten Werte in IDE entfernen (anzahlStrecken, anzahlFahrer und strecke (bis auf bei den tatsächlichen strecken in spezifisch/strecken))
- modifiziertes Backup speichern und wiederum kopieren, spezifisch/fahrer und spezifisch/strecken komplett löschen (müssen auf eine reine Basis (automatisch errechnete Werte alle auf 0) importiert werden, sodass Cloud Functions die Werte richtig errechnen)
- doppelt modifiziertes Backup speichern
- spezifisch/fahrer und spezifisch/strecken in Datenbank löschen
- doppelt modifiziertes Backup einspielen
- einfach modifiziertes Backup einspielen -> alle Werte werden von Cloud Functions gesetzt
- Datenbankregel root/.validate auskommentieren

Achtung: NIE spezifisch/klassen löschen (schwer zu reparieren)

## Datenbank auf Backup zurücksetzen, ohne Cloud Functions zu triggern
- in Realtime Database Rules root/.validate auf false setzen
- temporär (ohne commit) Datei functions/src/index.ts leeren
- aus project root `firebase deploy --only functions` ausführen und Löschen bestätigten
- Backup über Firebase Console einspielen
- Datei functions/src/index.ts rollbacken bzw. undo
- selben Befehl wieder laufen lassen, kurz abwarten
- Datenbankregel root/.validate auskommentieren