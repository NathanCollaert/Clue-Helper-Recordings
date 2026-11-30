# Clue Helper recordings

The golden recordings of [Clue Helper](https://github.com/NathanCollaert/Clue-Helper)'s step campaign: one per clue step
played and finished in the dev client, by tier under `campaign/`. The plugin's `CampaignGoldensTest` replays each one
and fails when its route, guide lines or targets change.

They live here so a plugin update does not carry them. The plugin pins the commit it replays in its `recordings.pin`;
clone this repo beside the plugin (`Clue-Helper` and `Clue-Helper-Recordings` in one folder) to run the campaign tests.

## Layout

- `campaign/<tier>/<slug>.json`: what the step's first plan was planned from, one field per line. A large value (a
  quest list, a bank, the house) is named under `shared` by a hash; `bankedChanges` is what the banked snapshot changes
  in `player`; `itemNames` lists the items whose names come from `item-names.tsv`.
- `campaign/<tier>/<slug>.scene.gz`: the collision flags around the start, where the step needs them.
- `campaign/<tier>/expected.txt`: the outcome the tester signed off, a block per step sorted by key. `gradlew
  acceptTickChanges` rewrites only this file.
- `campaign/shared-values.tsv`: hash, then the value. `campaign/item-names.tsv`: item id, then its name.

The plugin's dev client writes all of these: none is edited by hand.

## Plans

`plans/` holds single plans replayed by the plugin's `RecordedRoutesTest`: a slow-plan recording from the dev client
(`.json`) or the replay block of a route report a player agreed to publish (`.txt`), named after what it pins, and the
route each signed off in `plans/expected.txt` (the file's name, a tab, the route). A case is added by hand: its file and
its line.
