[← Profile](https://github.com/davidnwanolue)

# Brick Derby

Brick Derby is a private Roblox driving game in development. Players launch a vehicle into buildings, review the result and return to their garage. One design question was how to keep a large collection usable on a phone.

## A garage with 150 cars

Rendering every vehicle tile would mean keeping many off-screen previews alive. The inventory instead reuses a small set of tiles as the player scrolls.

| Check | Observed result |
| --- | --- |
| Scroll through a test collection of 150 vehicles | At most 16 tiles mounted at once |
| Open an empty collection | Empty state displayed |
| Test copy after the interface update | 35 of 35 regression checks passed |

The tile count measures how many previews were mounted. It does not establish a frame rate or a percentage improvement.

## My contribution and checks

I reviewed the design options, chose the inventory and results layouts and requested rollback copies before installation. AI coding tools helped implement the Luau screens and run tests in Roblox Studio. Desktop and simulated phone checks included selecting vehicles, retrying a run and replaying a crash.

Physical phone and controller checks remain open for this version. The place and its source are private.
