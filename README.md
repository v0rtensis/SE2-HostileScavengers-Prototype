# SE2HostileScavengers

Space Engineers 2 prototype plugin: at most once an hour, a hostile scavenger ship appears 10 km
out, announces it has found "easy pickings", flies to your base, and puts out a crew of 1-10
NPCs with grinders who strip your blocks (bigger crews bring riflemen). Kill 80% of the crew or badly damage their ship and
they flee ("too dangerous, we're out of here"). Killed scavengers drop backpacks with the parts
they stole plus some random items.

Video examples
Fight them off: https://youtu.be/feVf8IAngpE
Leave them to it: https://youtu.be/N8HY1JHIG0A

## Before you run it

This is a prototype plugin, not part of the game. A plugin is code that runs inside Space
Engineers 2 with the same access to your PC as any program you start, and it is not signed or
checked by anyone. Only run it if you trust the person who gave you this zip, and back up any
save you care about first.

## Try it (in a COPY of your world)

1. Make a test copy of a world. Close the game, then in File Explorer open
   `%APPDATA%\SpaceEngineers2\AppData\SaveGames`, copy your world's folder, and paste it back
   (e.g. `My World - Copy`). Or load the world in game and use **Save As** with a new name.
   The scavengers really grind blocks off your base, so never test in the original.
2. Start the game with the plugin: double-click `launch.cmd` (zip), or run `run-game.ps1` (source).
   Prefer Steam? Add `-plugins:"C:\full\path\to\SE2HostileScavengers.dll"` to the game's Launch Options.
3. Load the **copy**. You need at least one grid you own. The biggest one counts as "your base".
4. Press **Numpad1** to call a raid now instead of waiting an hour. The "Scavenger Leader" announces them. The ship spawns 10 km out and takes about 2 minutes to arrive.
5. When it parks about 150 m out, the crew comes out and starts grinding. Shoot them (80% dead =
   repelled) or shoot the ship (25% damage = repelled). Collect the backpacks they drop.
6. Press **Numpad3** to send a raid away at any time.

To watch the crew deploy without a fight, switch your base turrets off in the control panel before
pressing Numpad1. Your turrets otherwise knock 25% off the ship at about 2.5 km and it flees before
it arrives.

## Turning it off

- **For good:** start the game normally from Steam, without `launch.cmd`/`run-game.ps1`, and
  remove the `-plugins:` Launch Option if you added one. The plugin isn't loaded and nothing
  in the game files was changed.
- **While playing:** set `"Enabled": false` in `HostileScavengers.json` (next to the DLL) and save.
  No new raids start, manual ones included. Press **Numpad3** to send away a raid already under way.

## What it does

- Automatic raids no more than once per hour (60-90 minutes apart; the first comes 60 minutes after loading).
- The ship is one of the game's own armed cargo/patrol ships (Renegade Pathfinder, Gladius, Centerline H2),
  owned by the game's hostile NPC faction. By default its turrets and guns are removed when it spawns
  (`"DisarmShip": false` keeps them live). Its red HUD marker shows the crew's tier and an ID,
  e.g. "Elite Scavengers KX-47" (`Tiers` / `MarkerColor` in the config).
- It spawns 10 km from your base and flies in, steering around asteroids and other grids. On the way it
  taunts you at 5 km ("do you think they even see us coming?", 5 variants) and at 1 km ("oh, this is
  going to be fun", 3 variants).
- An NPC sits in its cockpit.
- The crew size (1-10) is decided when the ship spawns and sets its tier:
  - 1-3: **Rookie Scavengers**, all grinders. Each grinds 10 blocks.
  - 4-5: **Skilled Scavengers**, one of them with a rifle. Each grinds 25 blocks.
  - 6-10: **Elite Scavengers**, two of them with rifles. Each grinds 50 blocks.
  A grinder that reaches its count says so ("I've got all I can carry...", 5 variants) and flies back aboard.
  Once every grinder is full or dead, the rest are recalled and the ship leaves.
- It flies straight in and parks 150 m from the edge of your base (straight-line distance) at a random height of 40-80 m
  (`DeployDistance`/`DeployDistanceMax`, `HoldAltitude`/`HoldAltitudeMax`), measured around all your base's grids, or
  deploys where it is if something stops it getting closer.
  The crew flies over:
  - Grinders start on the outside of your base and grind their way in. A wall in their way becomes
    their next job, so they never pass through blocks. They go for a door first if they can see one.
    Ground-off parts go into their inventories.
  - Riflemen take a spot just outside your base and switch to the game's own combat AI, which hunts you.
- Repelled when 80% of the crew is dead or weapons (yours or your base turrets) have knocked 25% off the
  ship's integrity, or it is destroyed. Collisions don't count:
  a "we're out of here" line, survivors fly back aboard, the ship leaves.
- Who's talking: the **Scavenger Leader** announces the raid, taunts at 5 km and 1 km, and sends the crew out.
  A **Scavenger** shouts when they're repelled or their pockets are full. On the way out, 5 km from your base,
  the leader has a parting word: bitter if you beat them off ("we'll be back, and we're bringing friends"),
  smug if they got away with the loot (10 variants each; `BeatenLines` / `GotAwayLines` in the config).
- A ship that was repelled or got away with your parts keeps flying until it is 30 km out (`EscapeDespawnDistance`),
  so you can chase it down. A dismissed one (Numpad3) disappears at 12 km (`DespawnDistance`).
- After 12 minutes they leave with what they took, even if not everyone is full (`MaxRaidMinutes`).
- Each scavenger carries 1-3 random stacks (ores, parts, consumables). Killed ones drop a backpack
  with that and their stolen parts (the game's own death backpack).

## Keys

- Numpad1 - start a raid now (testing) - id `summon`
- Numpad3 - send the current raid away - id `dismiss`

To rebind, create `keys.json` next to `SE2HostileScavengers.dll`, e.g. `{"summon": "Keyboard::F6"}`.

## Tuning

`HostileScavengers.json` appears next to the DLL on first run. Edit it while the game runs; changes
apply within a second. In it you'll find timings, distances, speeds, crew size, the repel thresholds,
grind speed, loot, which ships are used, and all the lines (10 arrival and 10 repelled variants).

Ships: `ShipTemplates` takes the game's ships by name (`ArmedRenegadePathfinder`, `ArmedGladius`,
`ArmedCentreLineH2`, `ArmedCentreLineC`, `UnarmedPathfinder`, `UnarmedNova35`). It also takes your
own blueprints as `"bp:<name>"`. The Aquila only exists as the starter ship, not as a spawnable
template, so to use it: build or find one, save it as a blueprint named `Aquila`, and add `"bp:Aquila"`.

## Known limits

- Prototype: single player only.
- The grinders don't use the game's NPC AI (its behaviour trees are built for shooting). The plugin glides
  them jetpack-style and checks its line of sight with rays, so they won't take cover. Riflemen do use the
  game's AI, but only once they've landed (it walks: on a base in open space they may just stand and shoot).
- Grinding is done by the plugin with the game's grind steps, so grinder sparks/sound may not show.
- The "base" is the biggest grid you own plus your grids touching it.
- If you save mid-raid, the ship and crew stay in the save as ordinary hostile grids/NPCs.
- With the plugin loaded, the game's crash reporter fires on exit because it flags Harmony. It's harmless.
- Built against Space Engineers 2 4.0.0.3169 (Steam). A game update can break it.
- reads numpad 1 and 3 raw, so typing numbers with it will trigger the events.

## Logs

- Plugin: `%APPDATA%\SpaceEngineers2\HostileScavengers\`
- Game: `%APPDATA%\SpaceEngineers2\Temp\Logs\` (search for "Plugin NOT loaded" if nothing happens)

## Third-party

Uses [Harmony](https://github.com/pardeike/Harmony) (`0Harmony.dll`), MIT licence - see
`0Harmony-LICENSE.txt`.

## Build from source

`run-game.ps1` builds, deploys a copy to `bin\Deploy` and launches the game.
`package.ps1` makes the shareable zip in `dist\` (local only - nothing is uploaded).
