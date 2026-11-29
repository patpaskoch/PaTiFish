# Ingame Testing – PaTiFish

World of Warcraft: Forever
Interface: 16001

Diese Datei dokumentiert ausschließlich Tests im echten WoW-Client.

Automatisierte Tests, CI und Code Review zählen NICHT als Ingame-Verifikation.
Regeln und Eintragen von Ergebnissen: [PaTiAdmin/docs/TESTING.md](https://github.com/patpaskoch/PaTiAdmin/blob/main/docs/TESTING.md#in-game-test-files).

## Legende

- [ ] offen / noch nicht bestätigt
- [x] vom Owner im echten Client bestätigt
- ❌ FAIL = im echten Client fehlgeschlagen
- 🔧 FIX IMPLEMENTED = Codefix vorhanden, Retest noch offen
- ✅ VERIFIED = erfolgreich im echten Client bestätigt
- MANUAL RETEST REQUIRED = erneuter Test notwendig

## Laden (2026-11-20)

- [x] PT-FISH-001 PaTiFish erscheint in der AddOn-Liste mit Symbol und Beschreibung; Login ohne Lua-Fehler
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-002 `/pfish test`: die Leiste erscheint mit Beispielwerten (Angeln 75 / 150 (+25), Köder 8:30,
  Wurf-Balken), der Rahmen blinkt gelb; „Fänge“ öffnet links die Liste mit Beispielfischen; nochmal `/pfish test` → weg
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Angel und Waffen

- [x] PT-FISH-003 Knopf an der Minimap (Angel-Symbol) mit Waffen in der Hand und Angel in der Tasche: ein Klick legt
  die Angel an, die Leiste erscheint unten in der Mitte
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-004 Nochmal Minimap-Knopf (oder „Waffen“ in der Leiste): deine Waffen von vorher sind wieder in der
  Hand (auch Schild/Nebenhand), die Leiste verschwindet; Tooltip des Knopfs sagt jeweils, was er tut
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-014 Minimap-Knopf mit gedrückter rechter Maustaste ziehen, und ebenso mit Umschalt + linker Maustaste: er
  lässt sich überall hin ziehen (auch weg von der Minimap) und bleibt nach `/reload` dort; dabei wechselt nichts (keine Angel/Waffen); normaler
  Linksklick wechselt weiter; im Kampf lässt er sich nicht verschieben
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-005 Leiste verschieben, `/reload`: sie steht wieder dort; Einstellungen → Minimap-Knopf aus → Knopf weg
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Angeln

- [x] PT-FISH-006 „Auswerfen“ wirft die Angel aus; der Balken läuft ab, in den letzten 3 Sekunden gelb und der Rahmen
  blinkt; Fisch einholen → Balken leer, Blinken aus
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-007 Beim Auswerfen werden Effekte laut und Musik/Umgebung leise; etwa 15 s nach dem letzten Wurf sind
  deine Lautstärken wieder wie vorher; `/reload` mitten im Angeln → nach dem Laden wieder deine Lautstärken
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [ ] PT-FISH-008 Mit Köder in der Tasche: „Köder“ legt ihn an die Angel, oben steht „Köder: noch 10:00“ und zählt
  herunter; ohne Köder ist der Knopf grau
  - Owner 2026-11-21: auf der Testseite „Kann ich nicht testen“ (ohne Grund).
- [x] PT-FISH-009 Anzeige „Angeln x / y“ stimmt mit dem Fertigkeiten-Fenster; mit Köder steht „(+25)“ o. ä. dahinter
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-010 Hinweis unten: ohne Taste für „Mit Ziel interagieren“ steht der Weg zur Tastenbelegung; mit Taste und
  „Weiches Interagieren“ an: beim Platschen Taste drücken → Fisch wird eingeholt, ohne den Schwimmer anzuklicken
  - ❌ FAIL 2026-11-21
  - Owner: auf der Testseite „Geht nicht“; die Notiz ging verloren (Speicherfehler der Testseite, behoben 2026-11-21) – Owner fragen, was passiert ist.
  - ✅ VERIFIED 2026-11-26
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-011 Tastenbelegung > PaTiFish: Auswerfen, Köder und „Angel an / Waffen zurück“ lassen sich belegen und
  funktionieren
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-018 Mit PaTiAlerts (2026-11-21): auswerfen und nicht einholen → in den letzten 3 Sekunden erscheint in
  PaTiAlerts „Angel läuft gleich aus – neu auswerfen“ (gelb, Quelle PaTiFish) mit 3 s / 2 s / 1 s; Wurf endet oder
  Fisch eingeholt → Zeile weg; neu auswerfen → kommt beim nächsten Ablauf wieder
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-019 Einstellung „Rahmen blinkt …“ aus → auch in PaTiAlerts keine Zeile; `/pfish test` → nichts in
  PaTiAlerts; ohne PaTiAlerts angeln → kein Lua-Fehler
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Fänge
- [x] PT-FISH-016 Angel anlegen: die Fang-Liste ist gleich offen, am linken Bildschirmrand; verschieben → bleibt nach
  `/reload` dort; „Fänge“ oder ihr roter Kreis schließt sie, sie bleibt dann auch beim nächsten Angeln zu, bis du
  „Fänge“ wieder drückst
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Pfeiltasten
- [x] PT-FISH-017 Angel in der Hand: Pfeil hoch = Auswerfen, rechts = Köder, links = Fänge auf/zu, runter = Waffen
  zurück; danach laufen die Pfeiltasten wieder normal (Figur bewegt sich); Einstellungen → Pfeiltasten aus → die
  Pfeile bewegen wieder die Figur, auch mit Angel; Tastenbelegung im WoW-Menü bleibt unverändert
  - ❌ FAIL 2026-11-20
  - Owner: „Mit Ziel interagieren“ liegt auf Pfeil runter; der Hinweis sagt „Pfeil runter drücken“, das holt aber
    nicht ein (PaTiFish hatte die Taste mit „Waffen zurück“ belegt).
  - 🔧 FIX IMPLEMENTED 2026-11-20 (eine Pfeiltaste, die auf „Mit Ziel interagieren“ liegt, bleibt frei und holt ein)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

- [x] PT-FISH-020 Pfeil runter holt ein (Owner 2026-11-25): Angel anlegen, auswerfen (Pfeil hoch), warten bis der
  Schwimmer platscht, Pfeil runter drücken → der Fisch wird eingeholt. Die Zeile unter dem Wurfbalken sagt
  „Einholen: Pfeil runter drücken …“. Waffen zurück geht jetzt über den Knopf „Waffen“ oder das Minimap-Symbol;
  danach bewegt Pfeil runter wieder die Figur.
  - ❌ FAIL 2026-11-25
  - Owner: „es passiert nichts“ (Figur läuft nicht rückwärts, Fisch wird nicht eingeholt).
  - 🔧 FIX IMPLEMENTED 2026-11-25 („Weiches Interagieren“ zählt nur noch für Tastatur (Wert 2/3), nicht für
    „nur Controller“ (1); PaTiFish → Einstellungen → Häkchen „Weiches Interagieren für Tastatur“ setzen)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-25
  - Owner: „jetzt geht es“ (im Chat bestätigt).

- [x] PT-FISH-021 Neue Leiste (Owner 2026-11-25): Angel anlegen → oben breit „Auswerfen“, darunter drei Knöpfe:
  „Waffen“, „Einholen“, „Köder“. Vor jedem Namen direkt sein Pfeil (hoch, links, runter, rechts), Pfeil und Name
  mittig im Knopf. Maus über „Einholen“ erklärt Pfeil runter; ein Klick darauf tut nichts. Kein Knopf „Fänge“ mehr. Pfeil links legt die Waffen wieder an. Einstellungen → Pfeiltasten aus → alle
  Pfeile verschwinden. ••• → „Fänge“ (oder `/pfish catches`) blendet die Fang-Liste ein und aus. Nichts abgeschnitten
  - MANUAL TEST REQUIRED
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.

- [x] PT-FISH-012 Fisch fangen → „Fänge“ zeigt ihn mit Anzahl; mehr fangen → Zahl steigt, meiste oben; bleibt nach
  `/reload`; volle Tasche (Fisch bleibt liegen) zählt nicht
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Biss-Diagnose

- [x] PT-FISH-013 `/pfish diagnose`, auswerfen, auf Biss warten, einholen: im Chat stehen die Ereignisse mit Zeit; bitte
  den Chat-Ausschnitt an Claude schicken (zeigt, ob WoW den Biss meldet)
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Angel erkennen (2026-11-20)

- [x] PT-FISH-015 Angel erkennen (Owner 2026-11-20: „sagt, ich habe keine Angel in den Taschen“): Angel angelegt →
  die Leiste erscheint, Tooltip des Minimap-Knopfs „Waffen“; Angel in der Tasche → Tooltip „Angel an“, Klick legt sie
  an; bei Problemen bitte die Ausgabe von `/pfish debug` schicken (Zeile „Main hand …“)
  - ❌ FAIL 2026-11-20
  - Owner: Tooltip meldete „Keine Angel in den Taschen“, obwohl die Angel angelegt war (also auch in der Hand nicht
    erkannt).
  - 🔧 FIX IMPLEMENTED 2026-11-20 (bekannte Angeln per Item-Nummer, Untertyp-Name als dritte Prüfung, Taschen beim
    Drüberfahren neu gelesen; `/pfish debug` zeigt Klasse/Unterklasse der Waffe)
  - MANUAL RETEST REQUIRED
  - ✅ VERIFIED 2026-11-21
  - Owner: auf der Testseite mit „Geht“ bestätigt.

## Leiste ohne Angel öffnen (2026-11-29)

- ~~PT-FISH-022 Ohne Angel in der Hand (Angel in der Tasche), außerhalb des Kampfs: in PaTiSuite auf „Fish“ klicken →
  die Leiste erscheint, keine Meldung „im Kampf nicht möglich“; der linke Knopf heißt „Angel an“ und legt die Angel an
  (danach heißt er „Waffen“); nochmal „Fish“ in PaTiSuite → Leiste weg. Dasselbe mit `/pfish`: zusätzlich ein Hinweis
  im Chat, dass noch keine Angel in der Hand ist~~
  - RETIRED 2026-11-29 – Owner: „Fish“ aus soll die Angel weg- und die Waffen wieder anlegen; ersetzt durch
    PT-FISH-023 bis PT-FISH-025
- [x] PT-FISH-023 Waffen in der Hand, Angel in der Tasche, außerhalb des Kampfs: in PaTiSuite auf „Fish“ klicken → die
  Angel ist in der Hand, die Leiste erscheint, der Punkt bei „Fish“ ist grün; kein Hinweis „im Kampf nicht möglich“
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-024 Danach nochmal „Fish“ in PaTiSuite → die Angel ist weg, deine Waffen von vorher (auch Schild/Nebenhand)
  sind wieder in der Hand, die Leiste ist weg, der Punkt bei „Fish“ ist rot. Dasselbe mit `/pfish` (an und aus)
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-025 Gar keine Angel (weder Hand noch Tasche): „Fish“ in PaTiSuite → die Leiste erscheint trotzdem, der
  linke Knopf heißt „Angel an“; nochmal „Fish“ → Leiste weg, Punkt rot; kein Lua-Fehler, kein `ADDON_ACTION_BLOCKED`
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-026 `/pfish diagnose`, auswerfen, beim Wackeln des Schwimmers **etwa 2 Sekunden warten**, dann einholen:
  nach der ersten Liste folgt „alle Ereignisse der letzten 6 s vor dem Einholen“ (auch wiederholte, mit ×n); bitte
  beide Listen als Screenshot an Claude schicken (sucht ein Ereignis genau beim Biss)
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
- [x] PT-FISH-027 Waffen in der Hand, Fish in PaTiSuite an, `/reload` (Owner 2026-11-29: danach war die Angel in der
  Hand): nach dem Laden bleiben die Waffen in der Hand; ein Klick auf „Fish“ in PaTiSuite wechselt danach wie gewohnt;
  `/pfish debug` direkt nach dem Laden zeigt „Fish on/off swap: skipped (login/reload restore …)“
  - ✅ VERIFIED 2026-11-29
  - Owner: auf der Testseite mit „Geht“ bestätigt.
