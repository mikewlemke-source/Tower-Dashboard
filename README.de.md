# Tower-Dashboard

🇬🇧 **[English version](README.md)**

**Deine KI plant. Dein Dashboard hakt ab.** Ein kostenloses Windows-Programm für **The Tower**: Es liest den offiziellen Export des Spiels für externe Werkzeuge aus **BlueStacks**, zeigt alles übersichtlich – und macht dir per Klick die Datei, aus der ChatGPT, Claude oder eine andere KI einen kurzen Plan für deinen Account schreibt. Den Plan lädst du zurück ins Dashboard: Es prüft ihn gegen die Spieltabellen und hakt erledigte Schritte selbst ab.

### ⬇️ [Download: neueste Version](https://github.com/mikewlemke-source/Tower-Dashboard/releases/latest)

Unten bei „Assets“ die Datei `Tower-Dashboard-Setup-<Version>.exe` laden und öffnen.

![Plan-Modus](bilder/1-plan-modus.png)

## Was es kann

**Plan-Modus – das Herzstück**
1. **Für KI speichern:** ein Klick, dein ganzer Account in einer Datei – auch, was jedes offene Upgrade kostet und bringt (Spieltabellen der installierten Spielversion). Ein kurzer Fragebogen (Ziel, Echtgeld, Turniere …) statt viel Text.
2. **KI schreibt deinen Plan:** Datei an ChatGPT, Claude o. Ä. geben. Der Auftrag in der Datei verlangt einen kurzen Plan: zuerst **„Die 3 besten Schritte jetzt“**, dann kurze Schritte für die nächsten Wochen. Bevor die KI etwas empfiehlt, muss sie Möglichkeiten mit den Preisen und Werten aus der Datei vergleichen – es zählt die Rechnung, nicht die übliche Meinung. Bisher haben KIs mit Denkmodus (sie denken vor der Antwort gründlich nach) die Zahlen am genauesten nachgerechnet.
3. **Plan laden:** Das Dashboard liest den Plan und prüft ihn: Ein Sparziel unter dem Preis laut Spieltabelle oder ein Datum, das mit deinen Einnahmen nicht zu schaffen ist, bekommt ⚠. **„Korrektur für die KI kopieren“** legt die Fehler mit einer kurzen Anweisung in die Zwischenablage – bei der KI einfügen und den korrigierten Plan laden.
4. Bei jedem neuen Spielstand prüft das Dashboard selbst, was erledigt ist ✅, und zeigt Fortschrittsbalken ⏳. Neuer Stand → Plan neu prüfen → weiter. Gerade für Einsteiger: kein Wiki-Wälzen, du weißt immer, was als Nächstes dran ist.

**Alles im Blick**
- Jeder Run im Graph (Münzen/h, Zellen/h, Wellen/h …), Bestwerte je Tier, Todesursachen
- Münzen pro Tag, Stones je Turnier, Fortschritt über Wochen
- Workshop, Labs, Ultimate Weapons, Module, Karten, Relikte, Guardian, Bots, Vault – inklusive Kosten der nächsten Stufen und was bis Max fehlt
- Turniere mit Platz und Belohnung
- **Spiel-Update v30:** The Dome, Perks mit Erster Perk-Wahl, gebannten Perks und Perk-Presets
- **Deutsch oder Englisch:** Schalter „DE / EN“ unten links (neben der Versionsnummer) – auch die KI-Datei folgt der Sprache

![Graphen](bilder/2-graphen.png)

## So geht's

1. Setup laden (Link oben) und öffnen.
2. Windows zeigt einmal „Der Computer wurde durch Windows geschützt“. Das liegt nur daran, dass die Setup nicht kostenpflichtig signiert ist → **„Weitere Informationen“ → „Trotzdem ausführen“**.
3. **Einmal den Export im Spiel einschalten:** in The Tower **Einstellungen** öffnen, **unten 5× auf deine ID** tippen → **Spieleinstellungen** öffnen → ganz unten bei **External Tools Export** den Haken bei **„Auto Export for External Tools“** setzen und **„Manual Export“** tippen. Das Spiel schreibt den Export dann alle 5 Minuten neu.

   ![Spiel-Export einschalten](bilder/export-einschalten-de.png)

4. Programm starten – es erklärt selbst, wie du in BlueStacks ADB einschaltest. Dann **„Spielstand laden“**.

Voraussetzung: Windows-PC mit BlueStacks und The Tower (Version mit „External Tools Export“, Spiel-Update v30 vom 07.12.2026).

**Update von 1.8 oder älter?** Version 2.0 liest nur noch den offiziellen Export. Einmal im Spiel einschalten (Schritt 3), dann „Spielstand laden“. Run-Archiv und Fortschritts-Verlauf bleiben erhalten.

![Überblick](bilder/3-ueberblick.png)

## Datenschutz und Sicherheit

- **Liest nur.** Das Dashboard holt den offiziellen Export des Spiels (`tool_export.json`) aus BlueStacks und schreibt nie etwas ins Spiel.
- **Kein Entschlüsseln.** Seit 2.0 entschlüsselt das Dashboard die Spielstand-Datei (`playerInfo.dat`) nicht mehr. Es liest nur den Export, den das Spiel selbst für externe Werkzeuge bereitstellt.
- **Deine Daten bleiben auf deinem PC** – in `C:\Users\<dein Name>\AppData\Roaming\Tower-Dashboard\daten`.
- **Internet nur für Updates:** Beim Start fragt das Programm einmal hier bei GitHub nach einer neuen Version. Sonst geht nichts ins Internet, nichts wird gesammelt oder verschickt.
- **Die KI-Datei** landet auf deinem Desktop, ohne Spielernamen und ohne Konto-ID. Ob und welcher KI du sie gibst, entscheidest du.

## Fehler gefunden? Bitte melden! 🙏

Das Dashboard ist neu – jeder gemeldete Fehler hilft. Am einfachsten mit der **Feedback-Funktion** im Programm:

1. Unten links auf **„Feedback“** klicken.
2. Mit der Maus einen **Rahmen um die Stelle** ziehen, die nicht stimmt.
3. Kurz dazuschreiben, was falsch ist oder was du erwartet hättest.
4. **„Bild speichern“** – das Bild liegt dann auf deinem Desktop (`Tower-Dashboard-Feedback_….png`). Es wird nichts automatisch verschickt.

Das Bild dann an mich schicken:
- hier auf GitHub unter **[Issues → New issue](https://github.com/mikewlemke-source/Tower-Dashboard/issues/new)** (Bild einfach in das Textfeld ziehen; braucht ein kostenloses GitHub-Konto), oder
- im Clan-Discord direkt an mich.

Hilfreich dazu: die Versionsnummer (steht unten links im Programm) und was du vorher gemacht hast.

![Funktionen](bilder/4-funktionen.png)

## Fragen und Antworten

**Das Programm meldet, dass der Spiel-Export noch nicht eingeschaltet ist. Was tun?**
In The Tower Einstellungen öffnen, unten 5× auf deine ID tippen → Spieleinstellungen → bei External Tools Export den Haken bei „Auto Export for External Tools“ setzen und „Manual Export“ tippen (Bild unter „So geht's“). Kurz warten, dann noch einmal „Spielstand laden“.

**Das Dashboard zeigt ⚠ an Schritten meines KI-Plans. Was tun?**
Auf der Seite Plan „Korrektur für die KI kopieren“ klicken, den Text bei der KI einfügen, die den Plan geschrieben hat, und den korrigierten Plan mit „Plan laden …“ laden. Die Korrektur bittet die KI, nur die genannten Zeilen zu ändern – Häkchen an den übrigen Schritten bleiben.

**Wo werden Programm und Daten gespeichert?**
Programm: `C:\Users\<dein Name>\AppData\Local\Programs\tower-dashboard`. Daten: `C:\Users\<dein Name>\AppData\Roaming\Tower-Dashboard\daten`.

**Wie bekomme ich Updates?**
Gibt es eine neue Version, erscheint beim Start oben eine Leiste „Neue Version … ist da“. Ein Klick auf „Jetzt aktualisieren“ lädt und installiert sie. Ohne deinen Klick passiert nichts.

**Habe ich nach Updates das Programm mehrfach installiert?**
Nein. Die neue Version ersetzt die alte am selben Ort. Deine Daten bleiben erhalten.

**Wie deinstalliere ich es?**
Windows-Einstellungen → Apps → Tower-Dashboard. Deine Daten bleiben dabei liegen, falls du es später wieder installierst.

**Geht es ohne BlueStacks?**
Nein. Das Dashboard liest den Export des Spiels über BlueStacks auf dem PC.


## Rechte

© 2026 mikewlemke-source. Alle Rechte vorbehalten.

Das Tower-Dashboard darf kostenlos benutzt werden. Weitergabe bitte nur über den Download-Link oben. Das Programm oder seinen Code zu kopieren, zu verändern oder selbst weiterzuverbreiten ist nicht erlaubt.

Enthaltene Fremd-Bibliotheken (z. B. Electron, Chart.js, Schriften) stehen unter ihren eigenen Lizenzen.

The Tower ist ein Spiel von Tech Tree Games. Das Tower-Dashboard ist ein inoffizielles Fan-Tool und hat nichts mit Tech Tree Games zu tun.
