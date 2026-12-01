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
- **Deutsch oder Englisch:** Schalter „DE / EN“ unten links (neben der Versionsnummer) – auch die KI-Datei folgt der Sprache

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

## English

**Your AI plans. Your dashboard checks it off.** A free Windows program for **The Tower**: it reads your save from **BlueStacks**, shows everything clearly – and with one click creates the file from which ChatGPT or Claude writes a plan for your account. Load the plan back into the dashboard, and it checks off finished steps by itself.

### ⬇️ [Download: latest version](https://github.com/mikewlemke-source/Tower-Dashboard/releases/latest)

Under “Assets”, download and open `Tower-Dashboard-Setup-<version>.exe`.

**Language:** The program starts in English unless Windows is set to German. Switch any time with **“DE / EN”** at the bottom left, next to the version number – the AI file follows the same language.

### What it does

**Plan mode – the core**
1. **Save for AI:** one click, your whole account in one file. A short questionnaire (goal, real money, tournaments …) instead of a lot of typing.
2. **The AI writes your plan:** give the file to ChatGPT, Claude or similar – you get a step-by-step plan for the coming weeks.
3. **Load plan:** with every new save the dashboard checks by itself what is done ✅ and shows progress bars ⏳.
4. New save → re-check plan → keep going. Great for newer players: no wiki digging, you always know what comes next.

**Everything at a glance**
- Every run in a graph (coins/h, cells/h, waves/h …), best values per tier, causes of death
- Coins per day, stones per tournament, progress over weeks
- Workshop, Labs, Ultimate Weapons, Modules, Cards, Relics, Guardian, Bots, Vault – including the cost of the next levels and what is missing to max
- Tournaments with place and reward

### How to start

1. Download the setup (link above) and open it.
2. Windows shows “Windows protected your PC” once. That is only because the setup is not signed with a paid certificate → **“More info” → “Run anyway”**.
3. Start the program – it explains how to turn on ADB in BlueStacks. Then click **“Load save”**.

Requirements: Windows PC with BlueStacks and The Tower.

### Privacy and safety

- **Read-only.** The dashboard fetches the save from BlueStacks and never writes anything to the game.
- **Your data stays on your PC** – in `C:\Users\<your name>\AppData\Roaming\Tower-Dashboard\daten`.
- **Internet only for updates:** at start the program asks GitHub once for a new version. Nothing else goes online, nothing is collected or sent.
- **The AI file** is saved on your desktop, without player name and without account ID. Whether and to which AI you give it is up to you.

### Found a bug? Please report it! 🙏

The dashboard is new – every reported bug helps. The easiest way is the **Feedback** button in the program:

1. Click **“Feedback”** at the bottom left.
2. Drag a **frame around the spot** that is wrong.
3. Write briefly what is wrong or what you expected.
4. **“Save image”** – the picture is then on your desktop (`Tower-Dashboard-Feedback_….png`). Nothing is sent automatically.

Then send me the picture here on GitHub under **[Issues → New issue](https://github.com/mikewlemke-source/Tower-Dashboard/issues/new)** (just drag the picture into the text field; needs a free GitHub account). Helpful: the version number (bottom left in the program) and what you did before.

The Tower is a game by Tech Tree Games. The Tower-Dashboard is an unofficial fan tool and is not affiliated with Tech Tree Games. © 2026 mikewlemke-source – free to use; please share only via the download link above.

## Rechte

© 2026 mikewlemke-source. Alle Rechte vorbehalten.

Das Tower-Dashboard darf kostenlos benutzt werden. Weitergabe bitte nur über den Download-Link oben. Das Programm oder seinen Code zu kopieren, zu verändern oder selbst weiterzuverbreiten ist nicht erlaubt.

Enthaltene Fremd-Bibliotheken (z. B. Electron, Chart.js, Schriften) stehen unter ihren eigenen Lizenzen.

The Tower ist ein Spiel von Tech Tree Games. Das Tower-Dashboard ist ein inoffizielles Fan-Tool und hat nichts mit Tech Tree Games zu tun.
