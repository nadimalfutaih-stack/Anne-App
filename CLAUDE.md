# Anne-App („Mein Tag“)

Eigenständiges Projekt von Nadim für seine Frau Anne. Hat nichts mit der Wein-App oder „Meine Expedition“ zu tun.

## Arbeitsregel (wichtig)

- Vor jeder Änderung kurz auf Deutsch schreiben, **was** gemacht wird (was sich auf dem Bildschirm ändert und wo).
- Bei Design-Änderungen vorher ein Muster zeigen.
- **Erst nach Nadims „ja“ umsetzen.** Rückfragen und Erklärungen dürfen direkt beantwortet werden.
- Einfach und Schritt für Schritt erklären; Nadim ist kein Techniker.

## Was die App ist

- `prototyp/index.html`: die Web-App „Mein Tag“ (Tagesübersicht aus Annes Apple-Kalender).
- `docs/index.html`: daraus erzeugt mit `python3 scripts/build-pages.py`; wird über GitHub Pages ausgeliefert: https://nadimalfutaih-stack.github.io/Anne-App/ (Branch `claude/serene-hopper-pbi0tg`, Ordner `/docs`). Nach jeder Änderung an `prototyp/index.html` neu erzeugen.
- **Repo muss öffentlich bleiben**, sonst schaltet GitHub (kostenloses Konto) die Seite ab → „404 There isn't a GitHub Pages site here“ (passiert am 28.11.2026). Dann: Settings → Danger Zone → Change to public, danach Settings → Pages → Branch `claude/serene-hopper-pbi0tg`, Ordner `/docs` → Save. Nur „Mein Tag“ gehört in dieses Repo; Expedition-Marketing liegt in `meine-expedition-marketing`.
- Daten kommen vom iPhone-Kurzbefehl „Mein Tag“ über `#d=<Base64>`; eine Zeile pro Termin: `Titel;Start;Ende;Ganztägig;Kalender`. Datumsformat vom iPhone z. B. `20/11/2026, 06:00`. Der Teil nach `#` geht nicht an den Server.
- Angezeigt werden nur Annes Kalender: Kalender, Privat, Arbeit, Nadim, Unbenannter Kalender (Nadims Standardkalender, mit Anne geteilt; dorthin gehen neue Einträge von seinem iPhone).

## Festgelegtes Design

- Farbe „Salbei“, immer hell, kein Dunkelmodus, kein Sonnenlicht-Verlauf.
- Kompakter Kopf (Heute + roter Tageskreis + Datum in einer Zeile), hellgelbe Karte „Als Nächstes“.
- Neun Listen-Kacheln (3 × 3): Einkauf, Geschenke, Kinder, Unterlagen, Arzt, Haushalt, Treffen, Für mich, Sonstiges. Antippen zeigt nur diese Einträge des gewählten Tages, abhakbar.
- „Heute“, „Morgen“ und „Danach“: zuerst nur die Kacheln, Einträge erst nach Antippen einer Kachel.
- Kategorie kommt NUR aus dem Titel, nie aus der Uhrzeit (Anne trägt Zeiten willkürlich ein). Ein Eintrag kann in MEHRERE Kästchen (Abhaken gilt überall). Schlagwörter in `HINTS`: `words` = Teilwort, `whole` = nur ganzes Wort, `except` = hebt das Kästchen auf, `weak` = zählt nur, wenn sonst nichts passt. Ohne Treffer: Sonstiges.
- Kindernamen Hermine und Wim zählen als Kinder.
- **Fragefeld statt Sprachknopf** (seit 21.11.2026): unter den Kacheln ein Schreibfeld „Frag mich … z. B. Was muss ich morgen kaufen?“ + Knopf „Los“. Anne tippt oder diktiert über die iPhone-Tastatur (🎤 der Tastatur oder Wispr Flow). „Los“/Eingabetaste → `verstehen()` öffnet Tag/Kästchen oder sucht das Wort; sonst „Das habe ich nicht verstanden …“. Kein eigenes Mikrofon und keine Safari-Spracherkennung mehr. Eingabefeld mind. 16 px Schrift (sonst zoomt das iPhone).
- **Eintragen ohne Siri** (seit 21.11.2026, Nadim will kein Siri): Text im Fragefeld, der keine Frage ist (nicht mit Was/Wann/Wo/Zeig … beginnt), öffnet die Karte „Eintragen“ (Text, Tag Heute/Morgen/Übermorgen/Wochentag). Großer Knopf „✓ Eintragen“: speichert NUR in der App (localStorage `meintag-eigene`, nur auf diesem iPhone), steht sofort im passenden Kästchen, KEIN Apple-Fenster (das Fenster störte Nadim). Kleiner Knopf „📅 Auch in den Apple-Kalender“: speichert genauso und öffnet zusätzlich eine Kalender-Datei (.ics, ganztägig) → Apple-Fenster „Hinzufügen“. Dazu „Nur suchen“ / „Abbrechen“. Kommt derselbe Eintrag (gleicher Titel + Tag) später aus dem Kalender, wird die eigene Kopie entfernt; vergangene eigene Einträge verschwinden. Eine Webseite kann NICHT still in den Apple-Kalender schreiben. Kurzbefehl „Eintragen“ ist aufgegeben – Nadim nicht wieder damit belasten.
- **Datum im Text** (`datumAus()`, seit 21.11.2026): „Milch kaufen am 28. Dezember“ → Titel „Milch kaufen“, Tag 28.12. Erkannt werden: Tag + Monatsname, `28.12.`/`28.12.2026`, „am 28.“ (nächster 28.), „in 3 Tagen/2 Wochen“, „nächste Woche“, dazu wie bisher heute/morgen/übermorgen/Wochentag. Vergangenes Datum = nächstes Jahr. Eigene Einträge dürfen weiter als 14 Tage in der Zukunft liegen (stehen unter „Danach“, nach Datum sortiert). Alte eigene Einträge mit Datum im Titel werden beim Laden umgelegt.
- **Listen aufteilen** (`teile()`, seit 21.11.2026): Ein Eintrag mit mehreren Dingen wird in einzelne Einträge zerlegt (je eigenes Kästchen, einzeln abhakbar). Kalender-Einträge: nur Spiegelstrich-Listen (beginnt mit „-“ oder ≥ 3 Teile; „Arzt - Wim“ bleibt ganz), Kennung `Titel@Start#n`. Im Fragefeld zusätzlich bei Komma/Semikolon und bei „und“ – außer bei Personen/Verabredungen (mit/bei/von …, Kinder- oder Treffen-Wörter: „Hermine und Wim abholen“ bleibt ganz). Die Karte zeigt vorab „N einzelne Einträge: …“.
- „Danach“ im geöffneten Kästchen: Einträge nach Tag gruppiert, jeder Tag mit eigener Überschrift („Montag, 23. November“), nächster Tag zuerst; keine Datumszeile mehr unter dem Eintrag. „Heute“/„Morgen“ und die Liste „Erledigt“ unverändert (Nadims Wahl 21.11.2026).
- Suche (`passt()`): jedes Wort einzeln, Reihenfolge egal, auch als Wortteil; Endungen (-s, -e, -n, -es, -en, -er) und Füllwörter stören nicht. „hermines geburtstag“ findet „Hermine Kindergeburtstag“. Gesucht wird in Titel und Kästchen-Namen.
- **„Alles, was kommt“** (seit 21.11.2026): Knopf „🗓 Alles, was kommt · N Einträge“ unter dem Schreibfeld (Heute/Morgen/Danach). Übersicht aller offenen Einträge: „Diese Woche“ (bis Sonntag), „Nächste Woche“, danach Monat für Monat; links Tag, rechts Symbol(e) des Kästchens. Erledigtes/Gelöschtes fehlt. Zurück über die untere Leiste. Jede Zeile hat rechts einen Kreis: antippen (oder die Zeile) = auswählen (gelb hinterlegt), dann erscheint unten die dunkelblaue Leiste „N ausgewählt · Abbrechen · Löschen (rot)“ – bewusst klein und kompakt (Nadim wollte genau diese erste Fassung, nur kleiner; eine hellere Variante mit Papierkorb hat er abgelehnt); sie darf nie über den Rand ragen; Löschen entfernt alle gewählten auf einmal (mit „Rückgängig“) – gedacht für alles, was vor der Zeit schon erledigt ist. Achtung: Der Kurzbefehl liefert nur 14 Tage aus dem Apple-Kalender – spätere Monate zeigen nur in „Mein Tag“ Eingetragenes, bis im Kurzbefehl die 14 Tage erhöht werden (Nadim angeboten, noch offen).
- Abhaken: abgehakte Einträge bleiben an ihrem Platz stehen (durchgestrichen), damit man mehrere hintereinander abhaken kann; erst beim nächsten Öffnen des Kästchens stehen sie unten bei „Erledigt“ (Nadims Wunsch 21.11.2026).
- Löschen: einen ERLEDIGTEN Eintrag nach links wischen – sowohl frisch abgehakte (die noch an ihrem Platz stehen) als auch die in der Liste „Erledigt“ (weit = gelöscht, ein Stück = roter Knopf „Löschen“; Touch-Ereignisse, weil Zeiger-Ereignisse auf Nadims iPhone nicht reagierten), danach „Gelöscht · Rückgängig“. Eigene Einträge werden wirklich gelöscht; Kalender-Einträge nur in „Mein Tag“ ausgeblendet (localStorage `meintag-weg`), im Apple-Kalender bleiben sie. In den Kästchen sind offene Einträge nicht wischbar. Auf der Seite „Suchen“ ist JEDER Treffer wischbar, auch offene (Nadims Wunsch 21.11.2026, zum Aufräumen).
- Safari-Adresszeile zeigt „nadimalfutaih-stack.github.io“: bleibt so (Nadims Entscheidung 21.11.2026).
- Neue Einträge: localStorage `meintag-gesehen` merkt gesehene Einträge (Kennung Titel@Start, geänderte gelten als neu). Hinweis NUR im Kästchen: gelber Rand + „N NEU“; in der Liste oben, gelb hinterlegt, „NEU“-Schild. Kein gelber Streifen oben, keine Punkte auf Morgen/Danach (seit 21.11.2026 auf Nadims Wunsch). Kästchen öffnen = gesehen. Erstes Öffnen: nichts neu.
- Testlisten für die Zuordnung liegen in `tests/` (Format `Titel | Kategorie1, Kategorie2`, `-` = Sonstiges). Nach Änderungen an `HINTS` alle Listen prüfen.

## Symbol

- Home-Bildschirm-Symbol: Tagebuch „Nadim / Anne“ in Bordeaux, `prototyp/symbole/tagebuch-bordeaux.png` (Kurzbefehl → „Zum Home-Bildschirm“ → Foto auswählen).

Projektnotizen liegen in Notion unter Notizen → „Nadim – Neue Apps“ → „Anne Kalender-App“.
