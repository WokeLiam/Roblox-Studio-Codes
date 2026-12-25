# Roblox Studio: Codes

Codes for my Roblox games, one folder per game. A game reads its own file while it runs, so a new code reaches every server without a restart or a publish.

## Contents

- [Games](#games)
- [Add another game](#add-another-game)
- [How a game reads this repository](#how-a-game-reads-this-repository)

## Games

| Game | Codes file | Guide and current codes |
| --- | --- | --- |
| Last Man Standing | [Codes.json](Games/Last%20Man%20Standing/Codes.json) | [Open](Games/Last%20Man%20Standing/README.md) |

## Add another game

1. Make `Games/<Game>/Codes.json` and `Games/<Game>/README.md`. Copying the ones from Last Man Standing is the quickest start.
2. Copy `ServerScriptService.CodeManager` into the game and change the folder name in its two attributes, `Public` and `Private`. Spaces are written as `%20`.
3. Change what a code can give in that script, since each game has its own rewards.
4. Add a row to the table above.

## How a game reads this repository

Each game reads only its own `Codes.json`. A server fetches it when somebody types a code, at most once every 10 seconds. There are two ways to let it in:

| | Public repository | Private repository |
| --- | --- | --- |
| Set-up | Make this repository public. Nothing else. | Make a GitHub token and store it as a Roblox secret (below). |
| New codes work after | Up to about 5 minutes | A few seconds |
| Can players look codes up here? | Yes | No |

To keep it private:

1. On GitHub, open **Settings > Developer settings > Personal access tokens > Fine-grained tokens** and make one with access to **only this repository** and **Contents: Read-only**.
2. On the Roblox Creator Dashboard, open each game that uses codes, then **Secrets > Create Secret**.
3. Name it `CodesToken`, paste the token and set the domain to `api.github.com`.

The game uses the secret when it finds one, and the public address when it doesn't. When the token expires, make a new one and replace the secret.
