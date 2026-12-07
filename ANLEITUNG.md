# Messe-Gesprächserfassung – kurze Anleitung

**Adresse:** https://volkibautbots.github.io/messe-gespraechserfassung/

## Als App ablegen
- **iPhone/iPad (Safari):** Seite öffnen → Teilen → „Zum Home-Bildschirm“. Danach startet sie wie eine App und funktioniert auch offline (außer der optionalen Transkription beim ersten Laden).
- **Mac:** Safari → Ablage → „Zum Dock hinzufügen“, oder in Chrome/Edge über das Installieren-Symbol in der Adressleiste.

## Ablauf
1. **Veranstaltung oben festlegen** (einmal pro Messe). Neue Gespräche übernehmen sie automatisch.
2. Erfassen: Visitenkarte fotografieren, Blatt fotografieren, Audionotiz, QR-Ticket, Notiz tippen oder diktieren.
3. **Verarbeitung:** Die Texterkennung (Tesseract.js, Deutsch + Englisch) läuft im Browser. Visitenkarten-Felder werden automatisch zugeordnet; unsichere Zeilen stehen als Rohtext zum Zuordnen bereit. Blatt-Text kommt in die Notiz.
4. **Kurzprüfung:** Felder prüfen, „Kontakt ist: bekannt | neu“ wählen, Notiz bestätigen. Optional **Transkribieren** der Audionotiz (lädt einmalig ca. 70 MB, danach im Browser-Cache).
5. Pipedrive-Vorschau, Mailentwurf, To-dos: nur **Vorschau**, keine Pipedrive-Verbindung, nichts wird versendet.

## Wo liegen die Daten?
Nur in diesem Browser (localStorage, Audio in IndexedDB). Sicherung und Abgleich zwischen Geräten über **Einstellungen → Ordner wählen** (lokaler Google-Drive- oder OneDrive-Ordner) bzw. auf dem iPhone über **Sichern/Teilen** und **Datei importieren**. Browserdaten löschen = Gespräche weg, daher regelmäßig sichern.

## Grenzen
- Handschrift erkennt Tesseract oft schlecht, Druckschrift gut – Text immer nachbearbeiten. Skizzen werden nicht ausgewertet (nur Bildanhang).
- Transkription (Whisper tiny) ist brauchbar bei klarer Sprache, Fachbegriffe prüfen; auf älteren iPhones langsam. Alternative: Diktat.
- Kamera und Mikrofon brauchen https (auf GitHub Pages gegeben).
- Prototyp, Einzelnutzer, kein Team-Betrieb.
