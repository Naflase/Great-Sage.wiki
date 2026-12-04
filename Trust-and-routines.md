**English** · [Français](Trust-and-routines-fr)

# Trust and routines

These features appear only once the Sage owns the matching skill (see [Skills and growth](Skills-and-growth)). Until then, their phrases are ordinary requests.

## Trust page

Open it with "Great Sage, menu", then "trust".

Three switches, each off by default:

| Switch | What it skips |
|---|---|
| Free search | The confirmation before a web search. |
| Free web reading | The confirmation before reading a web page. |
| Subagents | The confirmation before Claude starts a subagent. |

Each switch appears only once you own its skill. Set it from the menu or by voice, as a whole phrase: "enable free search", "disable free search" (« active la recherche libre », « coupe la recherche libre »). On the trust page, a negative phrase never turns a switch on.

What the switches never change:

- Dangerous commands, sensitive files, paths outside the project and the app's private files are always asked or refused.
- Page reading skips the question only for an https page of a public host. Never http, localhost, an IP address, a one-word name, a local-network name such as `.local`, `.lan` or `.internal`, or a local file.
- An Agent call with any parameter beyond the usual ones (isolation included) is still asked. Subagents run in the foreground, inside their task.
- The switches apply to Claude only. Codex and the self-improvement tasks ignore them.

## Scheduled routines

Skill "Time Master" (« Maître du temps »).

| Say | French | What it does |
|---|---|---|
| "schedule every Monday at 9am, open my mail" | « planifie chaque lundi à 9 h, ouvre mon mail » | Creates a routine. |
| "list my routines" | « liste mes routines » | Reads them out. |
| "delete the routine 2" | « supprime la routine 2 » | Deletes one, by its number or its command. |
| "the routine 2 may edit" | « la routine 2 peut modifier » | Allows that routine to make changes. |
| "the routine 2 is read-only" | « la routine 2 reste en analyse » | Back to analysis only. |

- Each routine is reformulated and confirmed before it is saved.
- Routines are stored encrypted in `rituels.json` and run in Analysis mode by default.
- Even when a routine may edit, the Sage still asks you at every run.
- A missed slot is not caught up.
- Routines follow the video and mute rules.

## Observed sites

Skill "Supreme Guide" (« Guide suprême »). To suggest shortcuts, the Sage counts the sites you open:

- the hostname only, https only;
- kept 14 days, on your Mac, for at most 200 hosts;
- no path, query, page title or content.

Nothing is collected unless the skill is owned.

## Related

- [First launch and commands](First-launch-and-commands): the confirmation mode.
- [Privacy and security](Privacy-and-security): where these files live.
