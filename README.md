# Clue Helper v2: recordings

What the plugin's tests replay. Nothing here is written by hand: a file is saved from the plugin's development
client and checked in as it was saved. The two exceptions are the judge, which is built once, and the judge's
routes, which a test of the plugin writes from the judge.

| Folder | Will hold |
| --- | --- |
| `routes/` | `judge-routes.tsv`: the judge's route for each made-up account, step and start of a spread, a case a line, with what the account carries and wears only. `judge-routes-with-the-bank.tsv`: the same cases where the judge may also stop at a bank once, each stop with its tile and what is taken there. Both are written by the plugin's test `RoutesAgainstTheJudgeTest` with `-DwriteTheJudgesRoutes=true`, and written again only when the judge or the spread changes. Later also route cases: an account (what it carries, wears, has banked and has unlocked), a start and a clue step, with the route that was planned for it. The route tests plan each case again and compare. |
| `judge/` | The judge: a frozen build of v1 that the route tests ask for its route. See [`judge/README.md`](judge/README.md). |
| `sessions/` | Played sessions: what the client showed tick by tick while a clue step was done in the game. The guide tests replay each session and check that every sub-step is shown and ticked off as it was when played. |

The plan and every other document are in the tools repository, `..\Clue-Helper-Tools`.
