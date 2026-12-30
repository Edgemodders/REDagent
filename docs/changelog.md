# Changelog

What changed in each REDagent release, for players. Each release takes its notes from its section here: the GitHub release, and the version's changelog on the Nexus Mods page (the section's short Nexus summary).

How to keep it (the Edgemodders convention):

- With each change a player would notice, add a line under **Unreleased**, in its group: **New**, **Changed**, **Fixed** or **Other**. One change per line.
- Before a release, rename **Unreleased** to `## <version> (<date>)` and start a new empty **Unreleased** above it.
- With the rename, write the section's **Nexus summary** under its heading: an HTML comment that starts `<!-- nexus` and ends `-->`, with one short plain line per change a player would notice, each starting `New:`, `Changed:`, `Fixed:`, `Other:` or `Needs:`, at most 120 characters and 12 lines, no markdown. Nexus shows each line as one entry in a small text field. The comment hides it on GitHub and the docs site; the release workflow posts it with a "Full changelog" link and stops if it is missing or too long. Nexus cannot edit a changelog once posted.
- Links are full URLs, since the same text goes to GitHub.

## Unreleased

### Fixed

- A new mod goes into the game's own apps folder, never into a development folder (a tool's repository or a project set in REDnode's Settings), which REDagent now refuses; changing a mod that is already in a development folder still works when you ask.
- A new mod's manifest no longer takes your Windows user name as its author: REDagent leaves it out or uses the name you give.

## 0.4.8 (2026-12-30)

<!-- nexus
Needs: REDnode 0.65.3 or later; the test session limit needs REDnode 0.106.0
New: in a test session you allow, an assistant may use REDagent's chat, up to $2.00 of your key
Changed: an assistant never presses REDagent's Allow for writing files without your Run code box
-->

### New

- **A limit while an assistant tests for you** (with REDnode 0.106.0): when you allow a test session with the **REDagent and other assistants** box, an assistant such as Claude Code may type in REDagent's chat while you are away. REDagent then takes no new question once that session has spent $2.00 of your key (all chats and mods' questions, since the session started, counted by REDnode so a restart does not reset it); a question already being answered finishes. An assistant may not press REDagent's Allow for writing a mod's files unless the session also has **Run code**, and never changes REDagent's key or a mod's daily limit.

## 0.4.7 (2026-12-28)

<!-- nexus
Needs: REDnode 0.65.3 or later
New: REDagent's window has a close button in its title bar, like REDnode's other windows
Changed: REDagent's window can be resized from its lower right corner; REDnode keeps the size
-->

### Fixed

- REDagent's window has a ✕ close button in its title bar, as REDnode's other windows have. It switches REDagent off; turn it on again in the launcher.

### Changed

- REDagent's window can be resized: drag its lower right corner (420 x 480 at the smallest). REDnode keeps the size across starts.

## 0.4.6 (2026-11-25)

<!-- nexus
Needs: REDnode 0.65.3 or later; 0.73.1 or later for mods' model choice and answers with no tools
New: Continue in VS Code hands a chat to Claude Code with EDGEchat's /edge:continue
New: mods can ask for an answer with no tools, and pick Sonnet, Opus or Haiku
Changed: a mod's daily limit is $2.00 by default (was $0.25); limits you set stay
Changed: a mod's question now carries its whole context, up to 64 KB
-->

### New

- **Mods choose how REDagent answers** (REDnode #54: https://github.com/Edgemodders/REDnode/issues/54, with REDnode 0.73.1): a mod's `agent.ask` can say `tools: false`, so REDagent answers from the question and context alone, quicker and cheaper, and `model`: `"sonnet"` (the default), `"opus"` or `"haiku"`, each the newest model of its family; another name is refused. The Mods view shows a question's model and "no tools" beside its cost.
- **Continue in VS Code**: the chat's **VS Code** button writes the chat as a handoff file, puts `/edge:continue` on the clipboard, and says where the file is. In Claude Code with EDGEchat, `/edge:continue` picks the chat up in the editor (EDGEchat's part: https://github.com/Edgemodders/EDGEchat). The handoff holds what you asked, REDagent's answers and tool calls, the files it changed and the mods involved; never your key.

### Changed

- **A mod's daily limit is $2.00 by default** (was $0.25), so a mod that asks on its own, such as a social feed, does not stop working within the first hour. A mod still on $0.25 that you never set moves to $2.00 once; a limit you set stays as it is. Change it in **Chats**, **Mods**.
- **A mod's context is sent whole**, up to 65,536 characters of JSON (REDnode refuses more), where REDagent cut it at 8,000 characters before.

## 0.4.4 (2026-11-15)

<!-- nexus
Needs: REDnode 0.65.3 or later
New: REDagent makes and changes quickhacks with EDGEhack's tools, and tries them live in the game
Fixed: Set up the key did nothing once a key was saved; it is now Replace the key
-->

**Fixed**

- **Set up the key** did nothing once a key was saved, so an old or wrong key could only be changed in REDnode's Settings, Keys. With a key saved it is now **Replace the key**: REDnode's Key request window takes a new key in its place. When Anthropic refuses the saved key, REDagent says so and shows the button. Needs REDnode 0.65.3 or later.

**New**

- REDagent can make and change quickhacks with EDGEhack's tools (with REDnode 0.63.0 or later): find and describe the game's quickhacks, make a new one, change its costs, texts and effects, write its script, and try it live in the game, which puts it in V's backpack. Its quickhacks go on EDGEhack's Desk unless you give it a WolvenKit project. Every change asks you first, once for all the changes you asked for in one go.

## 0.4.1 (2026-11-01)

**Fixed**

- Answers to other mods' questions (`agent.ask`, as in the Ask mod) held a note REDagent wrote before looking something up, run into the answer ("Need player ref.V has ..."), and Markdown marks such as `**` shown as they are. A mod now gets only the answer, in plain text.

**Changed**

- Your Anthropic API key is now one of the keys every EDGE tool shares (REDnode 0.48.0, https://github.com/Edgemodders/REDnode/issues/23): **Set up the key** opens REDnode's own Key request window, where you paste it once, and it is changed or removed in REDnode's Settings, under Keys. A key REDagent kept before is offered to the shared keys at your first question, then deleted; if you decline, REDagent keeps using its own copy.
- Needs REDnode 0.50.2 or later. REDagent's briefing, its copy of REDnode's guide, now comes from REDnode 0.50.2, so the mods it writes can use what REDnode added since 0.38.1.

**New**

- Knows EDGEmat's material tools, which REDnode 0.45.0 runs for in-game assistants: ask REDagent to find a garment's materials, explain their layers, or recolor them in your WolvenKit project. Searches run at once; changes ask you first.

## 0.3.2 (2026-10-25)

**The first release for game version 2.5**, with REDnode 0.38.1. For game 2.31, use REDagent 0.3.1.

**Changed**

- Needs REDnode 0.38.1 or later, on game version 2.5.
- REDagent's briefing, its copy of REDnode's guide, now comes from REDnode 0.38.1: it knows development folders, calling other packages (mod services) and describing a service, so it can write mods that use them.

## 0.3.1 (2026-10-24)

**The last release for game version 2.31**, like REDnode 0.37.0. The next release moves to 2.5 with REDnode.

**New**

- Uses the tools other mods offer through REDnode (REDnode 0.36.0 and later): those that only read run at once, the rest ask you first, as the game API's calls do. Questions from mods may use only the reading ones.

**Other**

- The guide shows where to allow REDnode's tools: REDnode's Mod Manager, since a new package is not in the launcher until you pin it.

## 0.3.0 (2026-10-23)

The first release, for game version 2.31. REDagent is an assistant inside Cyberpunk 2077, powered by Claude, that writes, runs, checks and fixes REDnode mods with you while you play. It uses your own Anthropic API key.

**New**

- A chat window over the game, with Opus 5.5 or Sonnet 5.5 and a cost meter.
- Reads REDnode's Mod log, the game's state, overlay windows and their console, TweakDB and the game itself, through REDnode's tools.
- Writes and edits REDnode mods in the apps folders, showing each change as a diff for you to allow or deny, with a backup and Undo.
- Takes a picture of the game's screen when it needs to see it.
- Swaps changed archives into the running game, after asking you.
- Chats are kept across game starts, with their Undo.
- Other mods can ask REDagent questions (`agent.ask`), once you allow them, within a daily spending limit per mod.
- Asks you before every call that could change your game, and before every archive swap. Reads of quest facts and the journal (REDnode's `game_facts` and `game_journal`) do not ask.
- Gets Anthropic's Claude Agent SDK, which it runs on, at first start: press **Get the Agent SDK** in its window. It downloads about 140 MB from Anthropic's own packages on npm into REDagent's data folder, checked against npm's integrity hashes, so the download of REDagent itself stays small.
- For game version 2.31 only, like REDnode. Needs REDnode 0.32.1 or later.
