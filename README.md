# Clue Helper v2: recordings

What the plugin's tests replay. Nothing here is written by hand: a file is saved from the plugin's development
client and checked in as it was saved. The two exceptions are the judge, which is built once, and the judge's
routes, which a test of the plugin writes from the judge.

| Folder | Will hold |
| --- | --- |
| `routes/` | `judge-routes.tsv`: the judge's route for each made-up account, every step with a place and four starts, a case a line, with what the account carries and wears only. `judge-routes-with-the-bank.tsv`: the same cases where the judge may also stop at a bank once, each stop with its tile and what is taken there. Both are written by the plugin's test `RoutesAgainstTheJudgeTest` with `-DwriteTheJudgesRoutes=true`, and written again only when the judge, an account or the list of steps changes, which takes about ten minutes. The plugin's tests read a spread of the steps out of them, and `gradlew wholeTestSet` reads them all. Later also route cases: an account (what it carries, wears, has banked and has unlocked), a start and a clue step, with the route that was planned for it. The route tests plan each case again and compare. |
| `judge/` | The judge: a frozen build of v1 that the route tests ask for its route. See [`judge/README.md`](judge/README.md). |
| `sessions/` | Not there yet: only the recordings of the campaign are kept, the test before the release in which every single clue step is played and each is recorded by itself. What the guide was given and what it held while a clue step was played, a file a step, named after the step's key. The plugin's test `RecordingsReplayTest` gives each to the guide again and fails where it holds something else; it is skipped while there is no folder. See "A recording" below. |
| `campaign/` | `campaign.json`, written by the campaign's panel in the development client at every change: the kit the steps of each tier start with, the order in which every clue step is played, and for each its verdict, its files in `sessions/`, the note, what looked wrong, the plugin's commit it was played at and a sum of its files (`fingerprint`), and what its recording and the plugin differ in where that is why it is to be played again (`changed`). Under `answers` stands what was answered to each thing the panel asked to look at, with the step, the day and the commit. A `*.moves.jsonl` here holds times that belong to no step; the campaign's page reads it too. Not there before the campaign was first opened. |
| `broken-off/`, `replaced/` | Not in git. Recordings of no whole play, each with the time before its name, and those a newer play replaced. |
| `screenshots/` | Not in git: a picture can show names and chat. The game as it was when a step was marked as failed, with the time before the name of its recording. |

## A recording

A file of `sessions/` has a JSON object a line, one for each game tick, in order and with none left out.

| Field | What it holds |
| --- | --- |
| `step` | The key of the step in hand. `null`, or another key, on the last line of a step that was played to its end. |
| `player` | The player's state: whole on the first line, after that only what changed. `null` is something that is gone. |
| `answer` | The route, or why there is none. Only on a line where the plugin made a new one: a line without it has the answer of the line before. |
| `shown` | What the guide held for the box. Absent where there was no box. |
| `carried` | The tile a clicked shortcut was taken from, on the ticks it carried the player. Absent on every other: a replay plays no click. |

- **Kept of the player:** the tile, what is carried and worn, the levels, the quests, what the plugin remembers of the
  account, the minute, and the vars a condition of the plugin reads. A tile is written "3200 3201 0".
- **Left out:** the bank, the group storage and the huntsman's kit, but for the items the step and the route's stop
  name. Nothing in a file names the player: no name, no account hash, no world and no chat. The levels together could
  be looked up in the hiscores.
- **Pretended:** in a step the campaign mocked, a key, a scroll or something seen can be one the game never gave: the
  campaign added it so that the step goes on. The file does not say which.
- **Made** by the campaign. A file begins with the bank closed. A
  second one of the same step gets a number; none is written over.
- **Made again** when the box changed on purpose, or when a class of the plugin that is written here got another shape:
  the old file is deleted and the step is played again.

## The moves of a recording

Beside each recording of the campaign stands `<its name>.moves.jsonl`: how long each piece of the way took (a move, a
crossing, a walk, the bank stop, the whole route), a JSON object a line, beside what the plugin's route counted for it.

| Field | What it holds |
| --- | --- |
| `kind`, `what` | What kind of piece it is, and which move or crossing. |
| `from`, `to` | The tiles it is taken at and leads to; for a move or crossing those of the plugin's data. |
| `line` | The line of the recording at which it begins. |
| `halfTicks`, `pricedAt` | How long it took and what the route counted, both in half ticks. |
| `ticksToTheLanding` | Until the landing alone. The piece goes on until the player could move again. |
| `clickedThrough` | `true` where the player clicked on until they moved, so that the end is exact. |
| `stalls` | At which ticks of the piece something held the player: an animation, a loading screen, a dialogue, a failed try. |
| `tickByItem` | At a bank: the tick at which each item the route asked was moved. |
| `notMeasured` | Why there is no time. |

What says nothing is left out. A file holds no click on anything the plugin does not name.

## The first version's way

Beside a recording of the campaign stands `<its name>.judge.json`: how the plugin's first version would have gone to the
step from where the player stood. It is missing where the step ended before the answer was there.

| Field | What it holds |
| --- | --- |
| `key` | The first version's own key of the step. |
| `line` | The line of the recording at which it was asked. |
| `askedFrom` | The tile it was asked from: the nearest to the player it can start at. |
| `route` | `halfTicks` in all, the `legs` with `kind`, `name`, `from`, `to` and `halfTicks`, and what is `withdrawn` on the way. With a bank stop the total holds the taking out, which no leg has. |
| `whyNone` | Why there is no route, in its place. |
| `signedOff` | What its own campaign signed off at the clue: each line's `kind`, `words` and `target`. |

Its times are its own and no price. Of the bank it names only what its route takes out.

The plan and every other document are in the tools repository, `..\Clue-Helper-Tools`.
