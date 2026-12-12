# The judge

A frozen build of Clue Helper v1. The route tests of v2 ask it for its route and compare: a route of v2 passes when
it takes the same ticks or fewer. It is used by tests only and never ships.

| | |
| --- | --- |
| File | `clue-helper-v1-29c3a36.jar` |
| Commit of v1 | `29c3a362609a` of 2026-12-10 ("Count every way into the own house: tablet Inside, portal Enter and DIQ") |
| Built | 2026-12-12, JDK 17 compiling for Java 11, against RuneLite 1.13.9 |
| SHA-256 | `7a0b7a3d703fd765d99f4e8cbe51b2a0b197b6b13ab78ee6395637561a4bdb66` |
| Holds | v1's main classes and its baked data. No test classes, and no RuneLite: the client is needed beside it. |

## How it was built

From an export of that commit, outside v1's folders:

1. `git archive 29c3a36 | tar -x -C <empty folder>`
2. `git init` in that folder. v1's build file asks git where it is and fails without a repository.
3. `gradlew jar --no-daemon -PruneliteVersion=1.13.9`
4. `build/libs/clue-helper-1.11.0.jar`, copied here under its new name.

The file is not replaced. A change to the judge is a new file with its own commit in the name, and a decision in
the register of the tools repository.
