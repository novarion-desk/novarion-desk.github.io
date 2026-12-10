# Teaching Cockpit: Arbeitsweise

Gemeinsame Notizen für alle Apps und die Startseite, für die Weiterarbeit mit KI-Assistenz.
Jede App hat zusätzlich eine eigene Datei (z. B. `ARBEITSWEISE.md` im Repo `grammatik-trainer`).

## Die Website

- Startseite: https://novarion-desk.github.io/ (dieses Repo, GitHub Pages).
- `index.html` ohne externe Abhängigkeiten. `img/` Vorschaubilder, `icons/` Symbole, `qr/` QR-Codes.
- Oben Fächerleiste und Filter Lehrpersonen/Schüler. Mittlere Kacheln mit Bild (2 Spalten Handy, 4 Computer).
- Sicherung der alten Startseite: Zweig `backup-startseite-2026-11-20`.
- Auf der Website nichts, was auf eine Person oder eine Schule zurückführt. Untertitel: «Apps für den Unterricht».

## Apps (Repos unter `novarion-desk`)

| Repo | App | Hinweis |
|---|---|---|
| `grammatik-trainer` | Grammatik Trainer | Auf der Website als Demo im Schüler-Modus («Beta»); mit Schreibcoach (KI-Textfeedback über Worker `tc-ki-proxy`, Endpunkt `/text`); seit 10.12.2026 Test-Werkstatt im Lehrerbereich (Abläufe aus geprüften Aufgaben, auch per KI zusammengestellt, Schalter «Nur geprüfte/Beides/Nur KI», KI-Aufgaben mit ✨; nur mit Lehrer-Login, nicht in der Demo); Satzglieder «Nur trennen/Nur benennen/Beides» (auch in der Demo) |
| `sek-planer` | Sek Planer | Wochenplanung, «Invite only», nicht für Schüler |
| `sek-zufall` | Zufallsgenerator | Login nur für Lehrpersonen, Demo-Klasse ohne Speichern |
| `notentrainer` | Notentrainer | Notenlesen Violin- und Bassschlüssel |
| `lightning` | Lightning | Live-Checks und Exit-Tickets, «Invite only · Demo frei» |
| `zeitstrahl` | Zeitstrahl | Geschichte/RZG, noch nicht auf der Website |
| `tensetrainer` | Tense Trainer | Englisch-Zeitformen |
| `englishlab` | EnglishLab | Englisch-Grammatik mit Theorie, Übungen (A/B/C), Suche, Wörterbuch, Lehrerbereich mit Folien; Kachel aktiv mit Öffnen, Demo und QR; Version 1.1 mit Vokabeltrainer; seit 2.24 mit Writing Coach (✍️, Textfeedback von Marty, englisch; Worker `tc-ki-proxy`, Endpunkt `/text`, `lang=en`, Prompts in `js/writing-prompts.js`; 2.25 Schreibaufträge pro Unit in `js/writing-tasks.js`; 2.25.1: «Kurz» ist Standard und zeigt alle Fehler, Startsprache A = English / B, C = Deutsch, Handschrift-Foto und PDF ohne Key über den Worker, pdf.js in `js/vendor/`; 2.30 Test-Werkstatt für Lehrpersonen (früher Übungsfolien): zusammenstellen, beamen, drucken, Abläufe im Lehrer-Konto gespeichert (2.31: Tense Trainer dort mit Zeitenwahl und Umformen); 2.35–2.44 (10.12.): Titelfolie beim Beamen; Tense Trainer mit «Umformen: Satzform» und «Umformen: Zeit»; Inhalte ausgebaut und gegengelesen, britisch/amerikanisch und mehrere Lösungen anerkannt, Test-Werkstatt zeigt in der Satzliste Aufgabe und Lösung; 2.28 Übung «Verbformen» mit wählbarem Anteil unregelmässig/regelmässig. Beides bei der Kacheltext-Überarbeitung nennen, sobald die Startseite wieder aktiv ist) |
| `caroule` | Ça roule | Französisch-Zeitformen, Kachel zunächst «Demnächst» ohne Link |
| `piano-levels` | Piano Levels | Platzhalter-Kachel (demnächst) |
| `fitness-timer/` (Unterordner dieses Repos) | Fitness-Timer | Private Trainings-App, gehört nicht zum Teaching Cockpit. Nicht auf der Startseite, keine Kachel, kein QR. Nur direkter Link; `noindex`. Daten nur lokal, kein Firebase |

## Gemeinsame Regeln

- Hochdeutsch, Schweizer Rechtschreibung (ss, kein ß). Apps zuerst auf Deutsch.
- Apps müssen auf dem iPad laufen (Schüler arbeiten mit iPads) und sich als App installieren lassen (eigenes Icon).
- Lehrer-Login mit Firebase (Auth/Firestore), Schüler ohne Login. Schlüssel nie in den Code schreiben.
- Zuerst analysieren und erklären, dann fragen. Nie ungefragt neu bauen oder einspielen.
- Vor jeder Änderung ein Backup. Inhalte: Prüfliste für die fachliche Kontrolle, erst nach ausdrücklichem Ja pushen.
- Design- und Funktionsänderungen immer auch in der Demo-Version und auf der Website mitführen.
- Neue Apps erst auf die Website, wenn es ausdrücklich gesagt wird. Bis dahin Kachel «Demnächst» ohne Link und QR.
- Später, noch nicht einbauen: Abo-Knopf pro App oder für die ganze Suite (Monatsabo).

## Offene Punkte

- Zeitstrahl: Entwurf im Zweig `entwurf-datum-ausfuehrlich` (Datum zur Jahreszahl, ausführlicher Text, PDF-Export, Teilen nur als Ansicht). Kachel noch offen (Fach «Fachübergreifend» oder «RZG/Geschichte»).
- Grammatik Trainer: Inhalte Thema für Thema nach den Unterrichtsunterlagen. Stand siehe `ARBEITSWEISE.md` im Repo `grammatik-trainer`.
- Schreibcoach (Stand 04.12.2026, Optimierung in Vorschau und echter App live; Worker 4.12. aktualisiert, Abschnitte aktiv): das/dass zählt als Grammatik, Pflichtkommas zusätzlich regelbasiert, lange Texte in Abschnitten korrigieren (Worker muss `chunk`/`chunks` beim Zählen der Limits berücksichtigen), Textmarkierungen nur bei kurzen Wort-Stellen, Kurzfazit und Schritte mit Textbezug. Seit 05.12.: «Kurz» nutzt dieselbe Fehlersuche per Vergleich wie «Ausführlich» und zeigt alle Fehler (nur weniger Rückmeldung); Vorschau auf Stand `gt-v28`. Prüfliste: Projekt-Dokument `pruefliste-schreibcoach-optimierung-2026-12-04.md`.

## Datenschutz

- Seite `datenschutz.html` (Stand 22.11.2026, vorläufig `noindex`, ohne Namen; Kontakt über «Feedback»). Entwurf und Hinweise: Projekt-Dokument `datenschutz-entwurf-2026-11-22.md`.
- Noch offen: Link «Datenschutz» im Fuss der Startseite (sobald die Hauptseite wieder aktiv ist) und in den Apps; eigene E-Mail-Adresse und Namen ergänzen, dann `noindex` entfernen; Schriften und Skripte selbst hosten.

- 2026-12-06: Update-Hinweis («Neue Version verfügbar») in allen Apps vergleicht nur noch den Inhalt von sw.js (Versionsnummer) statt ETag/Datum. Das Banner erscheint nur, wenn sw.js geändert wurde, also bei jedem Push die Cache-/VERSION-Nummer erhöhen.
