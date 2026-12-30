<p align="center">
  <img src="docs/assets/brand/banner.png" alt="REDagent: writes, runs and fixes REDnode mods with you, while you play. Powered by Claude. Runtime REDnode, model Claude Opus and Sonnet, changes shown as a diff with allow and undo." width="100%">
</p>

<p align="center">
  <a href="https://edgemodders.github.io/REDagent/"><img src="docs/assets/brand/badges/docs.svg" alt="docs: read the docs"></a>
  <img src="docs/assets/brand/badges/status.svg" alt="status: 0.4.8 released">
  <a href="https://github.com/Edgemodders/REDnode"><img src="docs/assets/brand/badges/rednode.svg" alt="runs in: REDnode"></a>
  <img src="docs/assets/brand/badges/claude.svg" alt="powered by: Claude">
  <a href="LICENSE"><img src="docs/assets/brand/badges/license.svg" alt="license: MIT"></a>
</p>

An assistant inside Cyberpunk 2077 that writes, runs, checks and fixes [REDnode](https://github.com/Edgemodders/REDnode) mods and overlay apps with you, while you play. Powered by Claude.

You ask, in a chat window in the game: "make me a mod that warns me when my health drops below 30%". REDagent writes the mod, REDnode's hot reload runs it, REDagent reads the mod's log and checks the game's answers through REDnode's game API, and fixes what is wrong. Every change to a file is shown to you first as a diff, and can be undone.

**[Read the guide](https://edgemodders.github.io/REDagent/guide.html)** &middot; [Docs](https://edgemodders.github.io/REDagent/) &middot; [Design](docs/design.md) &middot; [REDnode](https://github.com/Edgemodders/REDnode) &middot; [REDcode](https://github.com/Edgemodders/REDcode)

> [!NOTE]
> **Status: 0.4.8 released on 2026-12-30**, for game 2.5 and 2.51 (for 2.31, use 0.3.1): [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/35670) or [GitHub releases](https://github.com/Edgemodders/REDagent/releases). Needs [REDnode](https://www.nexusmods.com/cyberpunk2077/mods/35419) 0.65.3 or later (0.73.1 for mods' choice of model and answers with no tools). Phases C1 to C5 and C6a passed in game. 0.4.8 lets an assistant use REDagent's chat in a test session you allow, up to $2.00 of your key. 0.4.7 gives REDagent's window a close button and lets you resize it. 0.4.6 hands a chat to Claude Code with **Continue in VS Code** (EDGEchat's `/edge:continue`), lets mods ask for answers with no tools and pick Sonnet, Opus or Haiku, sends a mod's whole context, and raises a mod's default daily limit to $2.00. 0.4.4 made and changes quickhacks with EDGEhack's tools, and **Replace the key** swaps an old or refused Anthropic key in place. Phases and results are in [docs/design.md](docs/design.md); players start with the [guide](https://edgemodders.github.io/REDagent/guide.html).

## Install (developers)

1. Deploy [REDnode](https://github.com/Edgemodders/REDnode) to the game.
2. `cd redagent && npm install`
3. `.\tools\deploy.ps1 -GameDir '<your Cyberpunk 2077 folder>'`
4. In the game, allow REDagent to use REDnode's tools in the REDnode Mod Manager, then press **Set up the key** in REDagent and paste your API key into REDnode's Key request window.

`node tools/check-key.mjs` checks a key outside the game. `.\tools\brand\render.ps1` renders the banner, icon and badges.

| You need | Why |
|---|---|
| Cyberpunk 2077 on PC with REDnode | REDagent is a REDnode package |
| Your own Anthropic API key | REDagent calls Claude with your key, and you pay for what you use. No key ships with the mod |

Not affiliated with CD Projekt RED or Anthropic.
