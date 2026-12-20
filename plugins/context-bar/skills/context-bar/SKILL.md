---
name: context-bar
description: Set up, check, turn off, turn on or remove context-bar's status line, which shows how full the context window is, the 5-hour and 7-day limits and the session length. Use when the user runs /context-bar or asks to set up, change or remove the context bar.
argument-hint: "[setup | status | off | on | remove]"
disable-model-invocation: true
---

# Context bar

Look at what the user typed after `/context-bar` and follow the matching section. With nothing typed: do **Setup** if
`state.json` (below) doesn't exist, otherwise **Status**. For anything else, list the five options.

This plugin ships no code. Claude Code has a built-in status line: one setting that names a small program to run, whose
output is drawn in the terminal. Setup writes that program on the user's computer and points the setting at it. Drawing
it uses no tokens.

## Files

In a `context-bar` folder in the user's home folder:

- The status line program, named `bar` with the extension for its language.
- `state.json`: `on` (true or false), `ours` (the exact status line setting this skill wrote) and `previous` (the
  status line setting that was there before, or null).

The setting itself is `statusLine` in the user's own Claude Code settings file (the one for all projects). It is an
object: `type` is always `command`, `command` says what to run, and `refreshInterval` is in seconds.

## Rules for the settings file

- Show the exact change and ask before every write. Write only on a clear yes in this conversation.
- Before each write, copy the file next to itself with `.bak-context-bar` and the date and time added to its name.
- Change `statusLine` only. Afterwards check the file is still valid JSON; if it isn't, put the copy back and say so.
- If the file exists but can't be read as JSON, stop and say so. Don't repair or replace it.
- There is only one status line. If one is there that doesn't match `ours`, show it, say context-bar would replace it,
  and ask. On a no, leave everything as it is.

## Setup

1. Read the settings file. Deal with an existing status line as above before doing anything else.
   Tell the user if `disableAllHooks` is true there: it also turns the status line off, and changing it is up to them.
2. Find out which of these is installed and use the first: Node, Python 3, then on Windows the PowerShell that comes
   with it. Don't install anything. If there's none, say so and stop.
3. Check whether auto-compact is turned off in the settings (`autoCompactEnabled` is false). If so, leave the compact
   item out of the program.
4. Write the program from **What it draws**. Use only the language's standard library.
5. Test it with the sample inputs in **Tests**. Fix it until they all pass. Don't touch the settings before that.
6. Show the user the sample output and the exact setting, then ask to write it. Use the program's full path with
   forward slashes, in double quotes, and a `refreshInterval` of 60. On a no, offer to delete the program.
   For PowerShell, only override the script execution policy if the program won't run without it, only for this one
   program, and tell the user that the setting does that.
7. On a yes, write the setting, then `state.json`. If setup ran before, keep the old `previous` value unless the user
   has just agreed to replace a different status line.
8. Say it should appear straight away and stays on in every session until they turn it off, the limits fill in after Claude's first reply, and `/context-bar remove` undoes
   it. Uninstalling the plugin alone doesn't take the bar away.

## What it draws

The program reads one JSON object from standard input as UTF-8 and prints one or two lines as UTF-8. It never reads
other files, writes anything, starts anything or uses the network. Any field can be missing or null: leave that item
out. For input that isn't valid JSON, print nothing. Always exit with success.

**Line 1**, from `context_window`: a bar, then the percentage and the token counts, like
`██████████░░░░░░░░░░░░░░░░░░░░ 34% 68.0k/200.0k`

- Percentage is `total_input_tokens` divided by `context_window_size`, rounded. Don't use `used_percentage` here: it's
  measured against a different total.
- The bar is 30 cells: `█` for used, `░` for free. Round the used cells, keep them between 0 and 30, and show at least
  one when any tokens are used.
- If the `COLUMNS` environment variable is set, shrink the bar so the line is at least 4 columns narrower than that,
  down to 10 cells.
- Colour the used cells with standard ANSI colours: green under 60%, yellow from 60%, red from 85%. Dim the rest.
- If `context_window_size` is missing or zero, skip this line. Missing tokens count as 0.
- Token counts: from a million, one decimal and `M`; from a thousand, one decimal and `k`; otherwise the plain number.

**Line 2**, dimmed, the items that exist joined by two spaces, `·` and two spaces, like
`5h 42% (resets in 2h 14m)  ·  7d 80% (out in 23h 59m at this pace, resets in 3d 0h)  ·  62% of compact window  ·  session 2h 5m`

- `5h` and `7d`: `used_percentage` (rounded) and `resets_at` from `rate_limits.five_hour` and `rate_limits.seven_day`.
  `resets_at` is in seconds since 1970. Leave the brackets out when it's missing or already past.
- Pace, 7d only. Elapsed is 7 days minus the time left until the reset. Time until it runs out is
  (100 - used) x elapsed / used. Show it only when that is shorter than the time left. Never show it at 0% or 100%, or
  while less than a tenth of the 7 days has passed.
- Compact: `context_window.used_percentage`, rounded. It's already measured against the window auto-compact works to.
  Auto-compact starts a little before 100%, so never turn this into a number of tokens left.
- Session: `cost.total_duration_ms`.
- Times: under an hour as `14m`, under a day as `2h 14m`, otherwise `3d 0h`. Round down.
- If the line is wider than `COLUMNS` minus 4, drop whole items from the end until it fits.

## Tests

Run the program on each of these, with reset times worked out from the current time, and check the result:

1. Everything present: 68000 tokens of 200000, 5h 42% resetting in 2h 14m 30s, 7d 80% resetting in 3 days and 30
   seconds, compact 62%, session 7500000 ms. It should match the examples above, with the pace showing.
2. No `rate_limits`, null percentages and zero tokens: a 0% bar with no used cells, and only the session on line 2.
3. An empty object, and text that isn't JSON: no output and no error.
4. 7d at 10% resetting in 3 days: no pace shown. A reset time in the past: no brackets.
5. `COLUMNS` at 50: both lines at most 46 characters wide, not counting colour codes.

## Status

Change nothing. Say whether the status line setting matches `ours`, whether the program is still there, and whether
it's on. If something else has replaced it or the program is missing, say so and offer setup.

## Off and on

- **Off**: only if the current setting matches `ours`. Put `previous` back, or take the setting out if it was null.
  Then set `on` to false.
- **On**: needs `state.json` and the program, otherwise do setup. Write `ours` back, with the same question first if a
  different status line is there now; if the user agrees to replace it, save that one as `previous`. Set `on` to true.

## Remove

Do **Off** first if the bar is on. If the current status line isn't `ours`, leave it alone. If the user says no to the
settings change, stop: the program is still in use. Then ask before deleting the program and `state.json`, and delete
the `context-bar` folder only if it's empty. Mention that the settings copies are still there, and that the plugin can
be uninstalled from the plugin menu.
