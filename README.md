# Clue Helper v2: recordings

What the plugin's tests replay. Nothing here is written by hand: a file is saved from the plugin's development
client and checked in as it was saved. The one exception is the judge, which is built once.

| Folder | Will hold |
| --- | --- |
| `routes/` | Route cases: an account (what it carries, wears, has banked and has unlocked), a start and a clue step, with the route that was planned for it. The route tests plan each case again and compare. |
| `judge/` | The judge: a frozen build of v1 that the route tests ask for its route. See [`judge/README.md`](judge/README.md). |
| `sessions/` | Played sessions: what the client showed tick by tick while a clue step was done in the game. The guide tests replay each session and check that every sub-step is shown and ticked off as it was when played. |

The plan and every other document are in the tools repository, `..\Clue-Helper-Tools`.
