# Tower-Dashboard

🇩🇪 **[Deutsche Version](README.de.md)**

**Your AI plans. Your dashboard checks it off.** A free Windows program for **The Tower**: it reads your save from **BlueStacks**, shows everything clearly – and with one click creates the file from which ChatGPT or Claude writes a plan for your account. Load the plan back into the dashboard, and it checks off finished steps by itself.

### ⬇️ [Download: latest version](https://github.com/mikewlemke-source/Tower-Dashboard/releases/latest)

Under “Assets”, download and open `Tower-Dashboard-Setup-<version>.exe`.

**Language:** The program starts in English unless Windows is set to German. Switch any time with **“DE / EN”** at the bottom left, next to the version number – the AI file follows the same language.

![Plan mode](bilder/en-1-plan-mode.png)

## What it does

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
- **English or German:** “DE / EN” switch at the bottom left (next to the version number) – the AI file follows the language too

![Graphs](bilder/en-2-graphs.png)

## How to start

1. Download the setup (link above) and open it.
2. Windows shows “Windows protected your PC” once. That is only because the setup is not signed with a paid certificate → **“More info” → “Run anyway”**.
3. Start the program – it explains how to turn on ADB in BlueStacks. Then click **“Load save”**.

Requirements: Windows PC with BlueStacks and The Tower.

![Overview](bilder/en-3-overview.png)

## Privacy and safety

- **Read-only.** The dashboard fetches the save from BlueStacks and never writes anything to the game.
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

**Where are the program and the data stored?**
Program: `C:\Users\<your name>\AppData\Local\Programs\tower-dashboard`. Data: `C:\Users\<your name>\AppData\Roaming\Tower-Dashboard\daten`.

**How do I get updates?**
When there is a new version, a bar “New version … is available” appears at the top at start. A click on “Update now” downloads and installs it. Nothing happens without your click.

**Will updates install the program several times?**
No. The new version replaces the old one in the same place. Your data is kept.

**How do I uninstall it?**
Windows Settings → Apps → Tower-Dashboard. Your data stays in place in case you install it again later.

**Does it work without BlueStacks?**
No. The dashboard reads the save through BlueStacks on the PC.

## Rights

© 2026 mikewlemke-source. All rights reserved.

The Tower-Dashboard is free to use. Please share it only via the download link above. Copying, modifying or redistributing the program or its code is not allowed.

Included third-party libraries (e.g. Electron, Chart.js, fonts) are under their own licenses.

The Tower is a game by Tech Tree Games. The Tower-Dashboard is an unofficial fan tool and is not affiliated with Tech Tree Games.
