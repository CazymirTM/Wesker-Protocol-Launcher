# Changelog

Every release of the Wesker Protocol Launcher and of Wesker Powers, the mod it carries. The launcher shows this
file on its Changelog page.

## Launcher 1.5.0, Wesker Powers 1.6.0 (2026-12-29): Rage Mode your way
### New
- Rage Mode can wait for a key when the meter is full (J, or RB + D-pad up on a pad) instead of starting by itself.
- How long Rage Mode lasts and how long it cools down can be changed. The cooldown can be turned off.
- Never runs out: Rage Mode stays on until you press the key again.
- A refill key that skips the cooldown and fills the meter at once. Pick a key for it in the F2 window.
### Changed
- Without changes in the F2 window, Rage Mode works as before: it starts by itself, for 60 seconds, then rests for 7 minutes.
- The animations are the same. After updating, press Update and rebuild once.

## Launcher 1.4.2, Wesker Powers 1.5.2 (2026-12-23): The melee string stays on bosses
### Fixed
- The melee string let go of bosses that lose no health to it, such as the Tyrant in the coat, and Leon punched past them. The lock now stays on every boss.
### Changed
- Checked on Requiem's December 23, 2026 update (build 27285300) with REFramework nightly 01481. The update itself needed no changes.
- Verify REFramework now names nightly 01481 as the build Wesker Powers was tested with.
- The animations are the same. After updating, press Update and rebuild once.

## Launcher 1.4.1, Wesker Powers 1.5.1 (2026-12-23): The tentacles show again
### Fixed
- After starting the game, the virus tentacles were invisible for the whole session, although the grab itself worked.
### Changed
- The animations are the same. After updating, press Update and rebuild once.

## Launcher 1.4.0, Wesker Powers 1.5.0 (2026-12-23): Four tentacles, bosses too
### New
- The virus tentacle is now four tentacles from Leon's left hand: one on the neck, the others round the chest, the waist and a leg.
- Bosses can be grabbed, held, thrown, slammed and choked, the Tyrants and Victor included.
- Choking a boss takes 20 seconds from full health. The Virus tentacle section of the F2 window has a slider for it.
### Changed
- Enemies the story keeps alive tear loose at 10% health instead of dying.
- Enemies without a neck (the plant, the flesh bundle, the giant spider, Victor's last form) can't be held.
- The animations are the same. After updating, press Update and rebuild once.

## Launcher 1.3.0, Wesker Powers 1.4.0 (2026-12-23): The virus tentacle
### New
- Virus tentacle (H, or RB + LT on a pad): it shoots out of Leon's left hand, takes a common infected by the neck and holds it up.
- While he holds one: H throws it, C slams it into the floor, T chokes it to death, Z lets it go. On a pad: RB with LT, X, Y or A.
- The buttons show on screen while he holds an enemy, for keyboard or pad.
- Reach, throw speed and choke time are in the Virus tentacle section of the F2 window.
### Changed
- If another enemy hits or grabs Leon while he holds one, the tentacle lets go at once.
- After updating, press Update and rebuild once: there are six new animations.

## Launcher 1.2.0, Wesker Powers 1.3.3 (2026-12-23): Changelog in the launcher
### New
- Changelog page (bottom right): what changed in every version of the launcher and the mod, back to the first release.
- After the launcher updates itself, the main screen has a button that opens the new version's notes.
### Changed
- The mod is the same as in launcher 1.1.2. If you already have Wesker Powers 1.3.3, there is nothing to rebuild.
### Fixed
- In a narrow window, a long status line could push the buttons at the bottom right out of view.

## Launcher 1.1.2, Wesker Powers 1.3.3 (2026-12-22): Weapons put away during moves
### Changed
- Leon's weapons are hidden while a move plays and reappear as he settles back into his stance. Ammo, reloading and weapon switching work as before.
- The animations are unchanged. After updating, press Update and rebuild once.
### Fixed
- With a two-handed gun (rifle, machine gun, shotgun), a move started while walking or running kept Leon's left hand stuck to the gun and bent his arm. His hands are now free for the whole move.

## Launcher 1.1.1, Wesker Powers 1.3.2 (2026-12-21): Builds without DLC
### Changed
- When a game file really is missing, the builder names every missing file and tells you whether to update the game, verify its files or look for a newer Wesker Powers.
- A build takes about 2 seconds instead of 8: each game's archives are read once.
- The launcher also finds the games through Steam's app manifests and Steam's install path in the registry.
- The animations are unchanged. After updating, press Update and rebuild once.
### Fixed
- The build failed for players without Resident Evil Requiem's Deluxe Kit ("ch0100_08_61.mesh ... is not in Resident Evil Requiem"), and would have failed without Resident Evil 4's Separate Ways. No DLC is needed for either game now.
- The builder stopped reading a game's archives at a Fluffy Mod Manager placeholder. It now carries on, and skips mod paks.

## Launcher 1.1.0, Wesker Powers 1.3.1 (2026-12-17): Self-updates and Settings
### New
- The launcher updates itself: when it starts it looks for a newer version on GitHub and offers it. The download is checked against GitHub's checksum before it is put in place.
- Settings page: turn the update check on or off, and pick a theme (Default, Red, Yellow, Blue).
- Verify REFramework compares yours byte for byte with its official nightly build and checks the settings the mod needs.
- Verify mod files checks every file of the mod, with Repair when something is missing or changed.
- Play Resident Evil Requiem, right after a build.
### Changed
- The moves are unchanged. After updating, press Update and rebuild once.

## Launcher 1.0.0, Wesker Powers 1.3.0 (2026-12-17): Ten hand-made moves
### New
- Five dodges animated by hand for the mod: the Matrix lean (in slow motion), the duck under, the spin out, the low split and the bullet dodge (to either side, also slowed). Each has its own checkbox.
- With an enemy in reach, the lean and the duck under spring back into a palm strike, and the bullet dodge into a flying kick.
- Two counter strikes: the parry and palm, and the flying kick.
### Changed
- The hand-made moves end by stepping back into Leon's ready stance, gun up, and blend into the game's own animation.
- The launcher is the only way to install: the manual zip and Build animations.bat are gone.

## Launcher 1.0.0, Wesker Powers 1.2.0 (2026-12-17): Gamepad support
### New
- Every move on a gamepad: hold RB / R1 and press A for the Wesker step, B blur dash, X melee string, Y counter, RT brutal kill or LB taunt counter. The left stick aims the step and the dash, and every button can be changed.
- RB / R1 + View / Create opens the settings window in a gamepad view.
- A Controller section in the settings window, for the mouse.
### Changed
- The game doesn't see the buttons used for a move, so a move never also interacts, reloads or quick-turns. A quick tap of RB alone still heals.
- The mod turns itself off completely whenever Leon isn't the player (Grace's chapters, cutscenes).
- Rage Mode, its meter and its cooldown wait during loading screens and Grace's chapters.
### Fixed
- Rage Mode's walk and run boost never followed the left stick.

## Launcher 1.0.0, Wesker Powers 1.1.0 (2026-12-17): The Wesker Protocol Launcher
### New
- One program carries the whole mod: it finds both games, checks them, installs the mod and builds its animations, with live progress and Cancel.
- If a run fails or is cancelled, your previous files are put back.
- Uninstall, after asking, and a log of every run.
### Changed
- The moves are the same as in 1.0.0.

## Wesker Powers 1.0.0 (2026-12-16): First public release
### New
- Wesker's moves from Resident Evil 4 (2023) Mercenaries on Leon: side steps, back hop, back handspring, high backflip, blur back and duck dodges, and the blur dash.
- The six-hit melee string (Bullet Rush) with lock-on, the counter and the taunt counter with three counter strikes, the brutal kill, and Wesker's Fatal finishers on stunned enemies.
- Krauser's lunge dashes: hold a direction and tap Z, and keep tapping to weave left and right.
- Rage Mode: a meter filled by damage and kills. When full, 60 seconds of fire aura, red eyes, harder hits, faster movement, health regeneration and auto-dodge, then a 7 minute cooldown.
- Strikes hit through the game's own damage, with hit reactions, knockdowns and throws.
- An in-game settings window (F2): every move on or off, with its key, speed and distance.
- Built with Build animations.bat from your own Resident Evil 4, fully offline.
