# Vokabeltraining

Latein-Vokabeltrainer (Latein → Deutsch) mit Spracheingabe, Wiederholungsrunde,
Auswertung im Zeitverlauf und Elternbereich.

- Läuft als statische Seite auf GitHub Pages (`index.html`).
- Anmeldung und Daten (Einstellungen, Vokabeln, Ergebnisse) liegen in Supabase,
  geschützt durch Row Level Security. Im Repository sind keine Vokabeln und keine Ergebnisse.
- Der Supabase-Schlüssel in `index.html` ist der öffentliche „publishable“ Schlüssel;
  er ist für den Browser gedacht. Ohne Anmeldung liefert die Datenbank nichts.
