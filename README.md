# Tower-Dashboard

**Deine KI plant. Dein Dashboard hakt ab.** Ein kostenloses Windows-Programm für **The Tower**: Es liest deinen Spielstand aus **BlueStacks**, zeigt alles übersichtlich – und macht dir per Klick die Datei, aus der ChatGPT oder Claude einen Plan für deinen Account schreibt. Den Plan lädst du zurück ins Dashboard, und es hakt erledigte Schritte selbst ab.

### ⬇️ [Download: neueste Version](https://github.com/mikewlemke-source/Tower-Dashboard/releases/latest)

Unten bei „Assets“ die Datei `Tower-Dashboard-Setup-<Version>.exe` laden und öffnen.

![Plan-Modus](bilder/1-plan-modus.png)

## Was es kann

**Plan-Modus – das Herzstück**
1. **Für KI speichern:** ein Klick, dein ganzer Account in einer Datei. Ein kurzer Fragebogen (Ziel, Echtgeld, Turniere …) statt viel Text.
2. **KI schreibt deinen Plan:** Datei an ChatGPT, Claude o. Ä. geben – du bekommst einen Plan für die nächsten Wochen, Schritt für Schritt.
3. **Plan laden:** Bei jedem neuen Spielstand prüft das Dashboard selbst, was erledigt ist ✅, und zeigt Fortschrittsbalken ⏳.
4. Neuer Stand → Plan neu prüfen → weiter. Gerade für Einsteiger: kein Wiki-Wälzen, du weißt immer, was als Nächstes dran ist.

**Alles im Blick**
- Jeder Run im Graph (Münzen/h, Zellen/h, Wellen/h …), Bestwerte je Tier, Todesursachen
- Münzen pro Tag, Stones je Turnier, Fortschritt über Wochen
- Workshop, Labs, Ultimate Weapons, Module, Karten, Relikte, Guardian, Bots, Vault – inklusive Kosten der nächsten Stufen und was bis Max fehlt
- Turniere mit Platz und Belohnung

![Graphen](bilder/2-graphen.png)

## So geht's

1. Setup laden (Link oben) und öffnen.
2. Windows zeigt einmal „Der Computer wurde durch Windows geschützt“. Das liegt nur daran, dass die Setup nicht kostenpflichtig signiert ist → **„Weitere Informationen“ → „Trotzdem ausführen“**.
3. Programm starten – es erklärt selbst, wie du in BlueStacks ADB einschaltest. Dann **„Spielstand laden“**.

Voraussetzung: Windows-PC mit BlueStacks und The Tower.

![Überblick](bilder/3-ueberblick.png)

## Datenschutz und Sicherheit

- **Liest nur.** Das Dashboard holt den Spielstand aus BlueStacks und schreibt nie etwas ins Spiel.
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

**Wo werden Programm und Daten gespeichert?**
Programm: `C:\Users\<dein Name>\AppData\Local\Programs\tower-dashboard`. Daten: `C:\Users\<dein Name>\AppData\Roaming\Tower-Dashboard\daten`.

**Wie bekomme ich Updates?**
Gibt es eine neue Version, erscheint beim Start oben eine Leiste „Neue Version … ist da“. Ein Klick auf „Jetzt aktualisieren“ lädt und installiert sie. Ohne deinen Klick passiert nichts.

**Habe ich nach Updates das Programm mehrfach installiert?**
Nein. Die neue Version ersetzt die alte am selben Ort. Deine Daten bleiben erhalten.

**Wie deinstalliere ich es?**
Windows-Einstellungen → Apps → Tower-Dashboard. Deine Daten bleiben dabei liegen, falls du es später wieder installierst.

**Geht es ohne BlueStacks?**
Nein. Das Dashboard liest den Spielstand über BlueStacks auf dem PC.

---

## English (short)

**Tower-Dashboard** is a free Windows tool for *The Tower*. It reads your save from **BlueStacks** (read-only, never writes to the game), shows runs, labs, modules, tournaments and progress, and exports one file you can give to ChatGPT or Claude to get a step-by-step plan. Load that plan back into the dashboard and it checks off completed steps by itself. The program is in German. Download: see the link above. Found a bug? Use the **Feedback** button (bottom left) to save a marked screenshot and post it under [Issues](https://github.com/mikewlemke-source/Tower-Dashboard/issues/new).

## Rechte

© 2026 mikewlemke-source. Alle Rechte vorbehalten.

Das Tower-Dashboard darf kostenlos benutzt werden. Weitergabe bitte nur über den Download-Link oben. Das Programm oder seinen Code zu kopieren, zu verändern oder selbst weiterzuverbreiten ist nicht erlaubt.

Enthaltene Fremd-Bibliotheken (z. B. Electron, Chart.js, Schriften) stehen unter ihren eigenen Lizenzen.

The Tower ist ein Spiel von Tech Tree Games. Das Tower-Dashboard ist ein inoffizielles Fan-Tool und hat nichts mit Tech Tree Games zu tun.
