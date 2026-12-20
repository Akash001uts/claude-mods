# context-bar

A bar for Claude Code in the terminal that shows how full your context window is. It's one skill (a Markdown file) that
sets up Claude Code's own status line for you, with no code in the plugin, so it fits the plugin directory's rules.

## What it does

I used to run `/context` every so often just to check how heavy a session was getting. This keeps the main numbers on
screen instead:

```
██████████░░░░░░░░░░░░░░░░░░░░ 34% 68.0k/200.0k
5h 42% (resets in 2h 14m)  ·  7d 80% (out in 23h 59m at this pace, resets in 3d 0h)  ·  62% of compact window  ·  session 2h 5m
```

- The bar is how full the context window is. It goes yellow at 60% and red at 85%.
- `5h` and `7d` are your usage limits (Pro, Max and Ultra accounts, after Claude's first reply). If you're going to run
  out of your 7-day limit before it resets, it says when.
- `compact window` is how far along you are towards auto-compact. It kicks in a bit before 100%.

## Install

Install Context Bar from Claude's plugin directory, then run `/context-bar` once. Nothing shows until you do. After that
it stays on in every session until you turn it off.

**Updating from 0.x?** The old bar came on by itself. This one doesn't, so run `/context-bar` once after updating.

My GitHub marketplace (`Akash001uts/claude-mods`) still has the full version with code, which shows more. It has the same
name, so install one or the other, not both.

## How to use it

| Command | What it does |
|---|---|
| `/context-bar` or `/context-bar setup` | Writes the status line script, tests it, shows you the settings change and adds it if you say yes |
| `/context-bar status` | Says whether it's on and working |
| `/context-bar off` / `on` | Takes the bar away (and puts back any status line you had before), or brings it back |
| `/context-bar remove` | Turns it off and deletes its files. Do this before uninstalling |

If another plugin has a `/context-bar`, use `/context-bar:context-bar`.

You only get one status line in Claude Code. If you already have one, setup shows it and asks before replacing it. A
project with its own status line setting shows that one instead while you're in it.

## What's different from the full version

- **Split by category** (system prompt, tools, memory files, messages): gone. Claude Code doesn't give a status line
  those numbers. Run `/context` to see them.
- **`/context-bar details`** and what your last turn used: gone.
- **Limits, resets, weekly pace and session length:** kept.
- **Tokens left before auto-compact:** changed to a percentage of the compact window.
- **Turning on by itself:** changed, you run `/context-bar` once.
- **Above or below the prompt:** gone. Claude Code decides where the status line goes.
- **Desktop app:** gone as far as I know, the docs only talk about the terminal.

Claude Code's built-in `/statusline` can also make you a status line from a description. This one is just my layout with
the weekly pace worked out, already specified and tested during setup.

## What it runs and stores

- **The script:** Claude writes it on your computer during setup, in Node, Python or PowerShell, whichever you have.
  Claude Code runs it after replies and once a minute. It only reads the numbers Claude Code hands it: no files, no
  network, no tokens.
- **Files it writes, with your usual permission prompts:** the script and `state.json` (whether it's on, plus the old
  and new status line settings) in a `context-bar` folder in your home folder.
- **Your settings:** only the `statusLine` entry in `~/.claude/settings.json`, after you see it and say yes. It copies
  the file first (a `.bak-context-bar` copy next to it).
- **What leaves the machine:** nothing from the script. During setup, Claude reads your settings file like any other
  file you open with it.

## Licence

MIT
