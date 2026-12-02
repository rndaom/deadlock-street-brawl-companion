<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="Street Brawl Companion: the best card, the next upgrade and everyone's build, drawn right into the Street Brawl HUD." />
</p>

<p align="center">
  <a href="https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest"><img src="https://img.shields.io/github/v/release/rndaom/deadlock-street-brawl-companion?style=for-the-badge&label=release&labelColor=0E100C&color=D4B475" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Frndaom.github.io%2Fdeadlock-street-brawl-companion%2Fversion.json&query=%24.clientVersion&label=deadlock%20client&style=for-the-badge&labelColor=0E100C&color=C49B55" alt="Deadlock client" />
  <img src="https://img.shields.io/badge/works%20with-CompLock%20HUD%2B%2B-8C6F3E?style=for-the-badge&labelColor=0E100C" alt="Works with CompLock HUD++" />
  <a href="https://github.com/rndaom/deadlock-street-brawl-companion/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/rndaom/deadlock-street-brawl-companion/ci.yml?branch=main&style=for-the-badge&label=tests&labelColor=0E100C&color=62E59B" alt="Tests" /></a>
</p>

<p align="center">
  <a href="https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest"><img src="docs/assets/btn-download.svg" height="56" alt="Download the mod" /></a>
  &nbsp;
  <a href="#auto-update"><img src="docs/assets/btn-autoupdate.svg" height="56" alt="Set up auto-update" /></a>
</p>

<br />

<p align="center">
  <img src="docs/assets/showcase.svg" width="100%" alt="Illustration of the draft screen: the companion stamps Headhunter as the best pick at +3.5, dims the other two cards, and explains the call in a column on the left." />
  <br />
  <sub><i>How the draft looks with the companion. Illustration; item names and numbers are examples.</i></sub>
</p>

<br />

<a name="features"></a>
<img src="docs/assets/chapter-features.svg" width="100%" alt="Chapter I: What it does" />

<p align="center">
  <img src="docs/assets/feature-draft.svg" width="49%" alt="01 Draft advice: the best card is stamped in under 30 ms, with win-rate edges on every card and a call when a re-roll beats all three." />
  <img src="docs/assets/feature-builds.svg" width="49%" alt="02 Live builds: tracks your items, your team's and the enemy's, plus live bullet and spirit resist, and keeps the picks inside your active-item cap." />
  <br />
  <img src="docs/assets/feature-tab.svg" width="49%" alt="03 Tab ability guide: hold Tab and the next upgrade lights up on your own ability bar, with a small reminder when AP is waiting." />
  <img src="docs/assets/feature-settings.svg" width="49%" alt="04 Escape settings: tune callouts, detail, dimming, animations and UI scale from Escape, Street Brawl. Saved between sessions." />
</p>

> [!NOTE]
> **Read-only and local.** The mod only reads Deadlock's own HUD panels. It never presses anything for you and sends no match data anywhere. Settings stay on your PC, and the only thing it fetches is a tiny `version.json` to see if an update is out.

<br />

<a name="install"></a>
<img src="docs/assets/chapter-install.svg" width="100%" alt="Chapter II: Install" />

1. **Download** `street_brawl_companion_dir.vpk` from the [latest release](https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest).
2. **Drop it into** `<Deadlock>/game/citadel/addons/` and name it the next free `pakNN_dir.vpk` (for example `pak08_dir.vpk` if CompLock already uses `pak01`–`pak07`).
3. **Launch Deadlock.** The overlay appears in your next Street Brawl draft.

> [!TIP]
> **Running CompLock?** You're already set up. It loads the `addons` folder, and the companion sits next to HUD++ with zero layout conflicts.

<details>
<summary><b>Not using CompLock?</b> Turn on the addons folder first</summary>
<br />

Open `<Deadlock>/game/citadel/gameinfo.gi`, find `SearchPaths`, and make sure these lines sit above `Game citadel`:

```text
Mod     citadel
Write   citadel
Game    citadel/addons
```

The auto-updater below adds them for you automatically, including after Deadlock patches reset the file.
</details>

<sub>To remove the mod, delete its `pakNN_dir.vpk` from the `addons` folder.</sub>

<br />

<a name="auto-update"></a>
<img src="docs/assets/chapter-update.svg" width="100%" alt="Chapter III: Auto-update" />

Add one line to Deadlock's **Launch Options** in Steam and the mod keeps itself current. Every time you press **Play** it checks for a new release, swaps in the new file, and puts the `addons` line back if a Deadlock patch removed it. If you're offline or anything looks wrong, the game simply starts as normal.

<details>
<summary><b>Linux</b> setup</summary>
<br />

1. Download [`sbc-launch.sh`](https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest/download/sbc-launch.sh) and make it runnable: `chmod +x sbc-launch.sh`
2. In Steam, open **Deadlock › Properties › General › Launch Options** and enter:

   ```text
   /path/to/sbc-launch.sh %command%
   ```

   Already using another launcher, like CompLock's `deadlock-launch`? Put `sbc-launch.sh` in front of it:

   ```text
   /path/to/sbc-launch.sh /path/to/deadlock-launch %command%
   ```
</details>

<details>
<summary><b>Windows</b> setup</summary>
<br />

1. Download [`sbc-launch.cmd`](https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest/download/sbc-launch.cmd) and [`sbc-launch.ps1`](https://github.com/rndaom/deadlock-street-brawl-companion/releases/latest/download/sbc-launch.ps1) into the same folder.
2. In Steam, open **Deadlock › Properties › General › Launch Options** and enter:

   ```text
   "C:\path\to\sbc-launch.cmd" %command%
   ```
</details>

<details>
<summary><b>How it keeps you safe</b></summary>
<br />

- Downloads only from this repository's GitHub releases, with short time limits so a slow network never holds up your game.
- Checks the file is a real Deadlock pack, carries the mod's marker, and matches the published SHA-256 before it replaces anything.
- Swaps the file in one step, so a failed download never leaves a half-written mod behind.
- In the game folder it only ever touches its own `pakNN_dir.vpk` and the `addons` line in `gameinfo.gi`.
- Want to check by hand? Run `sbc-launch --check`, or `sbc-launch --update-only` to update without starting the game.
</details>

**Launched without it?** When a newer version is out, an `UPDATE` badge appears next to **Street Brawl** in the Escape menu, with buttons to open the release page or copy the link.

<br />

<a name="developers"></a>
<img src="docs/assets/chapter-dev.svg" width="100%" alt="Chapter IV: For developers" />

<details>
<summary><b>Build from source</b></summary>
<br />

Needs **Node.js 22.15+** and a local Deadlock install. The packager patches the game's own layouts from your installed `pak01_dir.vpk`, so no Valve files live in this repository.

```bash
npm ci
npm run mod:install   # build and install into <Deadlock>/game/citadel/addons/
npm run typecheck
npm test
```
</details>

<details>
<summary><b>Refresh for a new Deadlock patch</b></summary>
<br />

```bash
npm run data:refresh   # new game data and Street Brawl statistics
npm test
npm run mod:install
npm run mod:manifest   # update docs/version.json for the release
```
</details>

<br />

<p align="center"><img src="docs/assets/rule.svg" width="100%" alt="" /></p>

<p align="center">
  <sub>Unofficial fan-made mod, not affiliated with or endorsed by Valve. Deadlock is a trademark of Valve Corporation.<br />
  The retired desktop app is preserved at tag <a href="https://github.com/rndaom/deadlock-street-brawl-companion/releases/tag/v0.8.0"><code>v0.8.0</code></a>.</sub>
</p>
