**English** · [Français](League-of-Legends-coach-fr)

# League of Legends coach

The coach is **optional and off by default**. Nothing is read until you turn it on.

Riot Games' legal notice for products that use its games and its API:

> Grand Sage isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

> **Not checked yet.** Nothing has been checked on a real League client. The client facts come from public documentation and are marked "to confirm" in the code.

## Rules the coach follows

- It reads only Riot's official local APIs on your Mac: the Live Client Data API during a game (`127.0.0.1:2999`) and the League client before and after it. Both are checked with Riot's root certificate.
- It never reads the game's memory, never injects anything and never looks at the screen.
- It makes no request to Riot's web API, and sends nothing to Claude, Codex or anyone else.
- Player names are never shown, spoken or logged.
- The only thing it writes to the client is one rune page named « Grand Sage », and only after you say yes.
- **Rule of conduct:** the coach does what the other League helpers do. As soon as Riot forbids a function, the Sage drops it.

## Turn it on

- From the Sage's menu: "Great Sage, menu" ▸ League coach ▸ On.
- From the menu bar menu: ◇ ▸ League coach ▸ On.
- By voice: "Great Sage, turn on the coach" ("turn off the coach" to stop it).

Both menus show the same switches: on, each function, and personal use. League must run in **borderless or windowed** mode; in exclusive fullscreen the coach can show nothing and says so.

## What it does

- **During the game.** Objective reminders, facts about your lane opponent, item choices, and checks at 10 and 20 minutes.
- **Before the game.** During champion select and at the loading screen, it shows a small card and says one short phrase at each moment, only while the card is in view. The card holds the pre-game plan: the matchup, the starting items, when the champion is strong or weak, a farming goal and the rune choices. The card leaves when the game clock runs, or after four minutes at the loading screen.
- **Rune import.** While the card offers a rune page, say "Great Sage, yes" (or "yes" while the Sage is already listening), or type "yes" in the Sage's input field. "import the runes" works too. The Sage writes the page into the one page it owns, named « Grand Sage ». It never writes to another page and never deletes one. With a full rune book, it writes nothing and says so. Switch: "Rune import".
- **After the game.** With "Post-game report" on (it is with the coach), a game of at least five minutes ends with a short report in a small window above the client. It never takes a click or the focus. It holds one to three points to work on (deaths, farming, vision, kill participation), from fixed rules, no AI; your farming against the plan's target; the plan's items against when you got them; your vision score, kill participation and share of the team's damage. The Sage says only a Japanese signal; the content is on screen.
- **Points to work on** are kept per champion and come back on the champion-select card when you pick the same champion.

## What it does not do (today)

- **Player profiles are withdrawn.** Riot's rules say "You may not maintain a public product with a development API key", and these profiles need a development key that each user pastes in. So they are withdrawn from the public app: no switch, no Riot key to paste, no call to Riot's web API, nothing on the card. The code stays in the repository; the profiles come back only once the Sage is a registered Riot product with a production key. A key stored in the Keychain by an earlier build can still be removed with ◇ ▸ League coach ▸ Riot key ▸ Delete the key.
- **The match plan is empty.** The plan's rows come from a table the maintainer builds from public ranked games. The table shipped today is empty, so champion select shows no plan, offers no rune page and says nothing yet. Its card can only show your points to work on, without a phrase. Nothing is invented.
- **No win percentage yet.** See below.

## Personal use: win percentage (off)

The personal-use level is for personal use only. It is **off by default**, and turning it on shows a warning first: it is a grey area that Riot has not approved, and it may put your League account at risk.

It adds two switches, listed only while personal use is on:

- **Live win percentage:** a chip under the game clock and messages such as « 62% ▲ 6 · Baron taken » or « Death #3 · 62 → 55% », plus the first percentage at the loading screen and the post-game curve. The model's weights are still placeholders until the maintainer trains it, and the app refuses them, so **no percentage appears today**.
- **Numbers advantage:** the message « 5 vs 3 for 28 s ». It works now.

The model is computed on your Mac and trained outside the app on public ranked games.

## Hide, show, position

- Say "Great Sage, hide" or "Great Sage, show" during a game, in champion select, at the loading screen while the card is up, or while a post-game report is open. Hidden, the coach shows and says nothing, from one game to the next, until "show".
- Said while only the post-game report is up, "hide" hides that report alone.
- At other times these words go to the Sage as an ordinary request.
- The coach's position can be moved (◇ ▸ League coach ▸ Position).

## Terminal commands

From `app/`:

| Command | What it does |
|---|---|
| `npm run coach:record` | Records a game. |
| `npm run coach:record-lcu` | Records the League client's answers. |
| `npm run coach:anonymise` / `npm run coach:anonymise-lcu` | Anonymise those recordings. |
| `npm run coach:matches`, then `npm run coach:builds` | Maintainer: build the match table. |
| `npm run coach:matches`, then `npm run coach:train` | Maintainer: train the win-percentage model. |

Recordings stay in `data/coach/enregistrements/`, which git ignores; they hold player names until you anonymise them. The maintainer scripts need a developer key in the `RIOT_API_KEY` environment variable, never in a file.

Data details: [docs/PRIVACY.md, section 2](https://github.com/Naflase/Great-Sage/blob/main/docs/PRIVACY.md#league-of-legends-coach-optional).
