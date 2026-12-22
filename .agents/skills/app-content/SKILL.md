---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer „Die Weimarer Republik“, Strang `geschichte/weltkrieg-weimar` der Lernlandkarte, Deutsch und Englisch.

## Curriculum

Deutschland, Sekundarstufe I, Geschichte. Orientierung: die Lernlandkarte (https://lernapps.net/apps/map/geschichte.json) und die Lehrpläne Hessen, Bayern, Nordrhein-Westfalen (Recherche des Epics lernapps/apps#546). Die Themen stehen je Bundesland in verschiedenen Jahren; deshalb nennt der Explainer nirgends eine Klassenstufe. Die App folgt der Karte.

## Competencies

Kapitel `republik` (`src/republik/`): `wiederholung` (Wiederholung: verfassung-des-kaiserreichs, epochenjahr-1917, frauenbewegung), `novemberrevolution`, `raete-oder-parlament`, `weimarer-verfassung`, `frauenwahlrecht`.
Kapitel `krisen` (`src/krisen/`): `wiederholung` (versailler-vertrag), `feinde-der-republik`, `inflation-1923`, `krisenjahr-1923`, `stabilisierung`.
Kapitel `ende` (`src/ende/`): `weltwirtschaftskrise`, `praesidialkabinette`, `aufstieg-der-nsdap`, `scheitern-von-weimar`.
Jede Seite übt die Kompetenz gleichen Namens; ihre „Ich kann …“-Sätze stehen in der Karte. Übungs-Ids stehen in den Dateien der Seiten.

## Content structure

Jede Seite: Abschnitt `einstieg` (Leitfrage, Ziel, Quelle oder Zeitstrahl), Abschnitte mit Erklärung und Quelle (je mit Quellenkärtchen als `table`), Abschnitt `uebung` (mindestens vier Übungen, gemischte Arten), Schluss mit Ausblick. Höchstens 350 Wörter Lesetext je Seite. Kapitelanfang: `ZeitstrahlAnzeige`. Kapitelende: Urteil zur Leitfrage des Kapitels (Seite `scheitern-von-weimar` im letzten Kapitel). Gegenwartsbezug am Ende des letzten Kapitels.

## Terminology

„Du“ in einfacher Sprache (ISO 24495), Englisch in plain English, „you“. Keine Klassenstufe. Jahre: „1918“, „1923“. Fachwörter beim ersten Vorkommen auf jeder Seite kurz erklärt; ein Glossarbegriff (`definition`) steht nur einmal in der App. Sprache der Täter und der NS-Zeit steht in Anführungszeichen („Volksgemeinschaft“, „Machtergreifung“). Die Republik heißt „Weimarer Republik“, die Verfassung „Weimarer Reichsverfassung“.

## Exercise patterns

- Quelle einordnen: `quote` oder `figure` im Material, `single-choice` zu Absicht oder Sicht.
- Grund wählen und Folge ableiten: `multiple-choice` und `single-choice`; falsche Optionen sind typische Fehlvorstellungen, gleich lang.
- Zuordnen: `matching` (Artikel zu Organen, Gruppen zu Zielen).
- Reihenfolge: `ordering` ohne Zahl in den Optionen.
- Zahl lesen: `number` mit Toleranz (Wahlergebnisse, Preise).
- Fieberkurve: Höhe der Krise einschätzen (`single-choice`), dann den Grund. Die Punkte (Jahr, Name, Stufe) stehen je Seite in den Props von `VerlaufskurveAnzeige`; sie wachsen von Seite zu Seite (1918, 1919, 1920, 1923, 1924, 1926, 1929, 1930, 1932, 1933). Eine Seite zeigt die bisherigen Punkte und einen offenen, den die Lernenden einschätzen.

## Figures

- `ZeitstrahlAnzeige` (G-01), `SchaubildAnzeige` (G-03, Daten `src/data/verfassung-weimar-{kaesten,pfeile,verben}.yaml`, Erweiterung `partikel` für „löst den Reichstag auf“), `VerlaufskurveAnzeige` (G-04, Fieberkurve): Kopien aus dem Branch `vorgaben`, nur Anzeige, mit `nojs`-Text.
- Wahlergebnisse 1928–1932: SVG `src/images/wahlen-1928-1932-de.svg` und `-en.svg` (eigene Darstellung nach der Statistik des Deutschen Reichs; Werte als Balkenbeschriftung, Alternativtext nennt alle Zahlen). Geändert wird jeder Wert in beiden Dateien.
- Originalbilder (Plakate, Foto, Geldschein) mit Nachweis (`source`, `author`, `licence`); Plakate der NSDAP und KPD nur als eingeordnete Quelle mit Kärtchen. Keine Fotos von Toten oder Gewalt.

## Components

Nur Anzeige, nichts anklickbar. Die Seite der Einführung erklärt, was man sieht; spätere Seiten nennen nur die Aufgabe.

| Name | Einführung | Bedienung | Begriffe | Beschriftungen |
|---|---|---|---|---|
| `ZeitstrahlAnzeige` | `republik/novemberrevolution` | lesen; später „Finde im Zeitstrahl …“ | „Zeitstrahl“, „Ausschnitt“ | „Maßstab: große Zeitleiste“, „Eingetragen:“, „Davor schon eingetragen:“; Marken „Verfassung“, „Börsenkrach“, „Hitler Reichskanzler“; nur Marken, die die Seite erklärt oder schon erklärt hat (Kapitelanfang: Überblick) |
| `SchaubildAnzeige` | `republik/weimarer-verfassung` | lesen; schmal ohne Pfeile, die Sätze tragen sie; später „Suche im Schaubild …“ | „Schaubild“, „Kasten“ | „Schaubild: Weimarer Reichsverfassung 1919“, Legende „Volk“, „Amt oder Anordnung“, „Parlament“, „Staatsoberhaupt“, „Wer darf was? In Sätzen:“ |
| `VerlaufskurveAnzeige` | `republik/novemberrevolution` | lesen; geschätzt wird in der Übung („Schätze in der Übung das Jahr … ein.“) | „Fieberkurve“, „Stufe“, fünf Stufen „stabil“ bis „sehr große Krise“ | „Fieberkurve der Republik“, „Noch offen:“; `nojs` nennt alle Punkte |
| Balkendiagramm (SVG) | `ende/aufstieg-der-nsdap` | lesen | „Balkendiagramm“, „Stimmenanteil“ | „Stimmenanteile bei Reichstagswahlen in Prozent“; hell 1928 bis dunkel November 1932 |

## Sources

Lernlandkarte; Lehrpläne HE, BY, NW; Fachliteratur: Heinrich August Winkler, „Weimar 1918–1933“; Eberhard Kolb, „Die Weimarer Republik“; Ursula Büttner, „Weimar. Die überforderte Republik“. Wortlaut der Verfassung: Reichsgesetzblatt 1919 (gemeinfrei). Wahlzahlen: Statistisches Reichsamt, „Statistik des Deutschen Reichs“. Ausgelassen, was die Forschung strittig sieht, ohne es zu nennen.

## Adding a chapter or round

1. Seite als Datei im Kapitelordner anlegen, in `pages` der `chapter.yaml` eintragen. 2. `competencies` der Karte nennen. 3. Muster der Nachbarseite kopieren (Einstieg, Quellenkärtchen, Übung). 4. Daten in `src/data/`. 5. 1 bis 3 ihrer Übungen in `selfAssessment` der `chapter.yaml` aufnehmen, wie Skill `lernapps-explainer-self-assessment` sagt. 6. `npx vp check --fix`, dann `npx --no -- lernapps check`, Commit.

## Rules learned from mistakes

Die Regeln zu Quellen und Bildern stehen in den Gemeinsamen Regeln des Epics (Abschnitt „Quellen und Bilder“): Originale statt Nachzeichnungen, Propaganda nur als eingeordnete Quelle, keine Fotos von Toten oder Gewalt. Übungen sind nicht ohne den Seitentext lösbar; falsche Optionen sind gleich lang. Eine Übung (auch `mistakes` und Distraktoren) zielt nur auf einen Fehler, den die Seite vorher erklärt hat.
