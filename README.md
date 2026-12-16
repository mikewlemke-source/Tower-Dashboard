# Tower-Dashboard

🇩🇪 **[Deutsche Version](README.de.md)**

**Your AI plans. Your dashboard checks it off.** A free Windows program for **The Tower**: it reads the game's official export for external tools from **BlueStacks**, shows everything clearly – and with one click creates the file from which ChatGPT, Claude or another AI writes a short plan for your account. Load the plan back into the dashboard: it checks the plan against the game tables and checks off finished steps by itself.

### ⬇️ [Download: latest version](https://github.com/mikewlemke-source/Tower-Dashboard/releases/latest)

Under “Assets”, download and open `Tower-Dashboard-Setup-<version>.exe`.

**Language:** The program starts in English unless Windows is set to German. Switch any time with **“DE / EN”** at the bottom left, next to the version number – the AI file follows the same language.

![Plan mode](bilder/en-1-plan-mode.png)

## What it does

**Plan mode – the core**
1. **Save for AI:** one click, your whole account in one file – including what each open upgrade costs and gives (game tables of the installed game version). A short questionnaire (goal, real money, tournaments …) instead of a lot of typing.
2. **The AI writes your plan:** give the file to ChatGPT, Claude or similar. The task in the file asks for a short plan: **“The 3 best steps now”** first, then short steps for the coming weeks. Before recommending anything the AI has to compare options with the prices and values from the file – the calculation wins, not the usual opinion. So far, AIs with a thinking mode (they think carefully before answering) have checked the numbers most accurately.
3. **Load plan:** the dashboard reads the plan and checks it: a savings goal below the price in the game tables or a date that your income cannot reach is marked ⚠. **“Copy correction for the AI”** puts the errors with a short instruction on the clipboard – paste it into the AI and load the corrected plan.
4. With every new save the dashboard checks by itself what is done ✅ and shows progress bars ⏳. New save → re-check plan → keep going. Great for newer players: no wiki digging, you always know what comes next.

**Everything at a glance**
- Every run in a graph (coins/h, cells/h, waves/h …), best values per tier, causes of death
- Coins per day, stones per tournament, progress over weeks
- Workshop, Labs, Ultimate Weapons, Modules, Cards, Relics, Guardian, Bots, Vault – including the cost of the next levels and what is missing to max
- Tournaments with place and reward
- **Game update v30:** The Dome, perks with first perk choice, banned perks and perk presets
- **English or German:** “DE / EN” switch at the bottom left (next to the version number) – the AI file follows the language too

![Graphs](bilder/en-2-graphs.png)

## How to start

1. Download the setup (link above) and open it.
2. Windows shows “Windows protected your PC” once. That is only because the setup is not signed with a paid certificate → **“More info” → “Run anyway”**.
3. **Turn on the game's export once:** in The Tower open **Settings**, tap your **ID at the bottom 5 times** → open **Toggles** → at **External Tools Export** tick **“Auto Export for External Tools”** and tap **“Manual Export”**. The game then writes the export every 5 minutes.

   ![Turn on the game export](bilder/export-einschalten-en.png)

4. Start the program – it explains how to turn on ADB in BlueStacks. Then click **“Load save”**.

Requirements: Windows PC with BlueStacks and The Tower (version with “External Tools Export”, game update v30 from 7 December 2026).

**Updating from 1.8 or older?** Version 2.0 only reads the official export. Turn it on once in the game (step 3), then click “Load save”. Your run archive and progress history stay.

![Overview](bilder/en-3-overview.png)

## Privacy and safety

- **Read-only.** The dashboard fetches the game's official export (`tool_export.json`) from BlueStacks and never writes anything to the game.
- **No decryption.** Since 2.0 the dashboard no longer decrypts the save file (`playerInfo.dat`). It only reads the export the game itself provides for external tools.
- **Your data stays on your PC** – in `C:\Users\<your name>\AppData\Roaming\Tower-Dashboard\daten`.
- **Internet only for updates:** at start the program asks GitHub once for a new version. Nothing else goes online, nothing is collected or sent.
- **The AI file** is saved on your desktop, without player name and without account ID. Whether and to which AI you give it is up to you.

## Found a bug? Please report it! 🙏

The dashboard is new – every reported bug helps. The easiest way is the **Feedback** button in the program:

1. Click **“Feedback”** at the bottom left.
2. Drag a **frame around the spot** that is wrong.
3. Write briefly what is wrong or what you expected.
4. **“Save image”** – the picture is then on your desktop (`Tower-Dashboard-Feedback_….png`). Nothing is sent automatically.

Then send me the picture here on GitHub under **[Issues → New issue](https://github.com/mikewlemke-source/Tower-Dashboard/issues/new)** (just drag the picture into the text field; needs a free GitHub account).

Helpful: the version number (bottom left in the program) and what you did before.

![Features](bilder/en-4-features.png)

## Questions and answers

**The program says the game export is not turned on yet. What now?**
In The Tower open Settings, tap your ID at the bottom 5 times → Toggles → at External Tools Export tick “Auto Export for External Tools” and tap “Manual Export” (picture under “How to start”). Wait a moment, then click “Load save” again.

**The dashboard shows ⚠ at steps of my AI plan. What now?**
Click “Copy correction for the AI” on the Plan page, paste the text into the AI that wrote the plan and load the corrected plan with “Load plan …”. The correction asks the AI to change only the listed lines – check marks on the other steps stay.

**Where are the program and the data stored?**
Program: `C:\Users\<your name>\AppData\Local\Programs\tower-dashboard`. Data: `C:\Users\<your name>\AppData\Roaming\Tower-Dashboard\daten`.

**How do I get updates?**
When there is a new version, a bar “New version … is available” appears at the top at start. A click on “Update now” downloads and installs it. Nothing happens without your click.

**Will updates install the program several times?**
No. The new version replaces the old one in the same place. Your data is kept.

**How do I uninstall it?**
Windows Settings → Apps → Tower-Dashboard. Your data stays in place in case you install it again later.

**Does it work without BlueStacks?**
No. The dashboard reads the game's export through BlueStacks on the PC.

## Rights

© 2026 mikewlemke-source. All rights reserved.

The Tower-Dashboard is free to use. Please share it only via the download link above. Copying, modifying or redistributing the program or its code is not allowed.

Included third-party libraries (e.g. Electron, Chart.js, fonts) are under their own licenses.

The Tower is a game by Tech Tree Games. The Tower-Dashboard is an unofficial fan tool and is not affiliated with Tech Tree Games.
