# Changelog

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
