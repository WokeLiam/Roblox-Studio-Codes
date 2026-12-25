# Roblox Studio: Codes

Codes players can type at the bottom of **SETTINGS** in *Last Man Standing*. The game reads [`Codes.json`](Codes.json) while it runs, so a change here reaches every server without a restart or a publish.

## Contents

- [Codes right now](#codes-right-now)
- [Add a code](#add-a-code)
- [What a code can hold](#what-a-code-can-hold)
- [Change or stop a code](#change-or-stop-a-code)
- [Titles you can give](#titles-you-can-give)
- [How the game reads this repository](#how-the-game-reads-this-repository)
- [History](#history)

## Codes right now

| Code | Gives | Runs out | Uses |
| --- | --- | --- | --- |
| `LASTMAN` | 30 lunches | Never | No limit |
| `ROUNDTHREE` | 15 lunches and a ring for Atlas | Never | First 500 players |

This table is only for people. The game reads `Codes.json`.

## Add a code

1. Open [`Codes.json`](Codes.json) and press the pencil.
2. Copy a block, paste it after the last one and change it. Every block except the last needs a comma after its `}`.
3. Press **Commit changes**.
4. Add a row to the table above and to the history below.

```json
{
  "codes": [
    { "code": "LASTMAN", "lunches": 30 },
    { "code": "WEEKEND", "lunches": 50, "men": 5, "expires": "2027-01-04" }
  ]
}
```

If the file has a typing mistake, such as a missing comma, servers keep using the last version that worked. New servers can't read any codes until it is fixed.

## What a code can hold

Only `code` is required. Give it at least one reward.

| Field | Example | What it does |
| --- | --- | --- |
| `code` | `"LASTMAN"` | What players type. Capitals and spaces don't matter. 40 characters at most. |
| `lunches` | `30` | Lunches to spend in the locker and on hats. |
| `men` | `5` | Men sent home, as a percentage of that player's goal for the day. `5` is 50 men on the first Monday, and far more later on. |
| `rings` | `1` | Rings for Atlas, kept in the SHOP until used. |
| `feasts` | `1` | "Lunch Is on Me" boosts, kept in the SHOP until used. |
| `title` | `"EARLY SHIFT"` | A title from the list below. |
| `expires` | `"2027-01-04"` | The last day it works, as year-month-day, in UTC. Leave it out for no end date. |
| `limit` | `500` | How many players can use it across all servers. Leave it out for no limit. |

Each player can use a code once.

## Change or stop a code

- **Stop a code:** delete its block. Players keep what they already got.
- **Change a reward:** edit it. Players who already used the code can't use it again.
- **Run an old code again:** give it a new name. Used codes are remembered by name.

## Titles you can give

Any title in the game except the leaderboard ones and THE FOREMAN. For example `EARLY SHIFT`, `OLD MONEY`, `SHOW-OFF` or `UNDERDOG`. Write it exactly as the game shows it.

## How the game reads this repository

A server fetches `Codes.json` when somebody types a code, at most once every 10 seconds. There are two ways to let it in:

| | Public repository | Private repository |
| --- | --- | --- |
| Set-up | Make this repository public. Nothing else. | Make a GitHub token and store it as a Roblox secret (below). |
| New codes work after | Up to about 5 minutes | A few seconds |
| Can players look codes up here? | Yes | No |

To keep it private:

1. On GitHub, open **Settings > Developer settings > Personal access tokens > Fine-grained tokens** and make one with access to **only this repository** and **Contents: Read-only**.
2. On the Roblox Creator Dashboard, open the game, then **Secrets > Create Secret**.
3. Name it `CodesToken`, paste the token and set the domain to `api.github.com`.

The game uses the secret when it finds one, and the public address when it doesn't. When the token expires, make a new one and replace the secret.

## History

| Date | Change |
| --- | --- |
| 2026-12-26 | First two codes: `LASTMAN` and `ROUNDTHREE`. |
