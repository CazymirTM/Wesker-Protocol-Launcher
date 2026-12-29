# Wesker Powers

A mod for **Resident Evil Requiem** that lets Leon fight like Albert Wesker.

It uses Wesker's own moves from Resident Evil 4 (2023) Mercenaries, put on Leon's skeleton, plus moves animated by hand for the mod. The moves hit through the game's own damage system.

![The Wesker Protocol Launcher](images/launcher.png)

**[Download the launcher](https://github.com/CazymirTM/Wesker-Protocol-Launcher/releases/latest)** (current version: launcher 1.5.0 with Wesker Powers 1.6.0)

## What's new

**Wesker Powers 1.6.0** opens up **Rage Mode**: start it yourself with a key when the meter is full, set how long it lasts and cools down, make it never run out, or bind a key that refills it at once. All in the F2 window.

**Wesker Powers 1.5.2** keeps the melee string locked on to bosses, including the ones that lose no health to it (the Tyrant in the coat). It is checked on Requiem's December 23, 2026 update (build 27285300) with REFramework nightly 01481.

**Wesker Powers 1.5.1** fixes the virus tentacles being invisible after starting the game.

**Wesker Powers 1.5.0** adds the **virus tentacle**, four of them, and they hold bosses too: press H (RB + LT on a pad) and they shoot out of Leon's left hand, wrap an enemy's neck, chest, waist and leg, and hold it up. Then throw it across the room (H), slam it into the floor (C), choke it to death (T) or let it go (Z). If another enemy hits Leon, he drops it.

**Launcher 1.2.0** added a Changelog page: what changed in every version of the launcher and the mod, back to the first release. The same list is in [CHANGELOG.md](CHANGELOG.md).

![The launcher's Changelog page](images/changelog.png)

**Wesker Powers 1.3.3:**

- **Fixed:** with a two-handed gun (rifle, machine gun, shotgun), a move started while walking or running kept Leon's left hand stuck to the gun. His hands are now free for the whole move.
- **Changed:** Leon's weapons are hidden while a move plays and reappear as he settles back into his stance. Ammo, reloading and weapon switching work as before.

**Updating:** let the launcher update itself (or download it again). If it then says **Update and rebuild**, press that once.

## What it does

- **Dodges:** Krauser's lunge dashes, Wesker's side steps, back hop, backflips and blur back, plus a Matrix lean, a duck under, a spin out, a low split and a bullet dodge
- **Melee string:** Wesker's six-hit Bullet Rush, locked on to the nearest enemy
- **Counters:** catch a hit in the counter stance and answer with a shoulder slam, palm strike, jump kick, parry or flying kick
- **Fatal finishers:** on a stunned enemy, Leon blinks in and lands one of Wesker's six finishers
- **Virus tentacle:** four tentacles out of Leon's left hand; grab an enemy, bosses too, then throw, slam or choke it
- **Rage Mode:** fighting fills a meter; when it's full, Leon burns for 60 s, hits harder, heals and dodges on his own. Start key, duration, cooldown and an endless mode are yours to set
- **Handguns and two-handed guns:** the moves work with either in hand, and Leon's weapons are put away while they play
- **Keyboard or gamepad**, with every key and button rebindable in an in-game window (F2)

## How it installs

The **Wesker Protocol Launcher** carries the whole mod. It finds both games in your Steam library, installs the mod into Requiem and builds the animations on your PC from your own copy of Resident Evil 4. **No Capcom files ship with the mod.**

To install, run `WeskerProtocolLauncher.exe` from anywhere and press **Install Wesker Powers**. After that, the launcher updates itself from this page's releases, and its Settings page can verify REFramework and the mod's files.

You need:
- Resident Evil Requiem and Resident Evil 4 (2023) on Steam
- [REFramework](https://github.com/praydog/REFramework-nightly/releases)

No DLC is needed for either game.

## Credits

- praydog for [REFramework](https://github.com/praydog/REFramework)
- kagenocookie for [RE-Engine-Lib](https://github.com/kagenocookie/RE-Engine-Lib) (MIT)
- The [egui](https://github.com/emilk/egui) authors
