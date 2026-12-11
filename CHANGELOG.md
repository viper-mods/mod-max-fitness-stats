# Changelog

## v0.2.11

- **Fixed: double presses in mod menus.** With several mods installed, one tap of an arrow key,
  Enter, the D-pad or A / Cross could count twice (moving two rows, or selecting and then closing
  the menu). Built on VIper 08494111, which stops the controller copy that older mods needed from
  being read a second time; one updated mod with a menu fixes it for every mod menu.

## v0.2.10

- **Your values are put back after every load.** The game doesn't keep what this mod writes: when a save loads, it brings back its own muscle, weight and fitness app levels. The mod now remembers every value you pick (in its own settings) and puts it back after each load, once the game is ready for it, retrying every 3 seconds until the game reads it back. This works with Lock off too; Lock still also undoes changes the game makes while you play.
- **"applying…" in the menu.** The game takes a new value a few seconds to half a minute after the mod writes it, so a row now says "applying…" until the game holds the value, instead of showing the old one.
- **Not fixed yet: the body.** This keeps the stat values and the fitness app levels set while you play, but it does **not** change how your character's body looks. The Body: Muscle and Body: Weight sliders set the game's numbers, but the game doesn't draw the body from them. We're still working out what the game draws it from.
- Values picked before this version are kept again after you pick them once more (with Lock on, all of them are kept).
- Fixed the id of one of the fitness app's stats in the mod's diagnostic log (0x6A2105EE).

## v0.2.9

- **New controller chord: View + D-pad down** (hold it, 600 ms) opens the mod menus, instead of L3 + R3, which also is the game's focus mode. Change it with `pad_menu_chord` under `[viper]` in this mod's settings (for example `"L3+R3"` for the old one), and `pad_menu_hold_ms` for the hold time. Every mod uses the same chord. Arrow keys and controller buttons count once in menus. New: `game_language` under `[viper]` runs the game in any of its 13 languages, Japanese included (VIper 3b3fe10f).

## v0.2.8

- **New: Body: Muscle and Body: Weight sliders** (0-100%), at the top of the menu. Muscle sets how muscular your character is (the game's own body muscle value) plus the fitness app's Muscle level; Weight sets the game's body weight value (50% is the normal build) plus the app's Weight level. Weight is never touched by Max All, and "Don't change (the game decides)" hands it back to the game.
- **Fix: the fitness app levels now stick.** The mod writes them through the game's own stat setter, so Muscle, Cardio, Focus and Weight show the level you picked (tested: 4/4, 4/4, 4/4 and 3/4 held while Lock was on). The game only accepts the write once your save has finished loading, a few seconds after you're in the world; Lock retries until it does.
- **Lock** ("Keep Custom Stat Levels Locked") now puts your values back every 3 seconds if the game changes them (training, eating, missions).
- Strength no longer changes the body: it covers melee stamina and strength only. If you had set Strength before, Body: Muscle starts at that value.
- Every row now says in plain words what it changes.
- Known: if you also use No Hunger, it keeps Weight at 50% or more.
- Built on VIper framework 7b79e34b.

## v0.2.7

- **Controller menus work alongside every other mod**: **L3 + R3** opens the newest mod's "VIper Mods" picker even when older mods are installed, and while any mod menu is open the game gets no controller or menu-key input at all (B no longer punches, D-pad up no longer opens the phone) until you let go of the buttons. Native DualSense under every runtime, LARP included (VIper 707533a1).

## v0.2.6

- **Controller menus**: this mod's menu now works with a controller, a native DualSense included. Press **L3 + R3** to open it (with several mods, pick it in the "VIper Mods" list); the D-pad or left stick moves, A / Cross selects, B / Circle goes back, LB / RB change pages, and L3 + R3 closes it. `[viper] pad_menu = false` in its settings turns this off (VIper aa18256e).

## v0.2.5

- Each stat in the menu now shows what the game holds for it right now, next to your slider value: the
  fitness app level (0/4 to 4/4) for Strength, Cardio and Focus, the character attribute rank for
  Strength, Cardio, Health, Focus and Shooting, and any game stat found for the others. A stat the game
  has nothing for shows "no game stat", so you can see which sliders do something.
- Known: the phone's fitness app and the character's body may not follow the values this mod writes.
  The mod writes the app's level stat directly; the game's own fitness code keeps its own copy of the
  level, which it updates only when the game raises its stat-changed event. Under investigation.
- Built on VIper framework 8711262f.

## v0.2.4

- **Fix: no more crash when the menu opens.** The previous release was built on a VIper menu change (text that shrinks to fit) that made the game crash with a "device removed" error whenever this mod's menu opened. The menu is back to the VIper 0.2.24 one; your keys and settings are kept (VIper 8711262f).

## v0.2.3

- Built on VIper framework 9d713180: menu text that is too long now shrinks, then ends in "…".
- No change to what the mod does or to its keys.

## v0.2.2

- Repository created from the VIper monorepo (`mods/examples/max-fitness-stats`). Same behaviour as the
  store's v0.2.2.
