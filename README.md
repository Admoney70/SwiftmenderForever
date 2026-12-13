# Swiftmender Forever

A World of Warcraft: **Forever** addon for Restoration Druids. It shows you at a glance who can be
**Swiftmended**, meaning who currently has **Rejuvenation** or **Regrowth** on them.

## Features

- **Raid frame markers:** a Swiftmend icon on every group member who can be Swiftmended. The icon has
  its own border (black, 1px by default), and the whole raid frame gets a border too (green, 2px).
  Each border can be turned off and has its own thickness and colour. The icon can show a spiral and
  a countdown for the HoT's remaining duration; each can be turned off.
  - While Swiftmend is on cooldown the markers **fade** (adjustable opacity, the default), are replaced
    by a **timer** showing the seconds left (only on players with your HoT; works in combat), or stay
    as they are (**None**). The timer's font, size, outline (Thick for bolder numbers) and colour can be
    changed; fonts shared through LibSharedMedia are listed too.
  - Optional overheal filter: only show a marker when the player is missing at least as much health as
    Swiftmend would heal. The heal is estimated from your Rejuvenation tooltip (scale it, or set a fixed
    amount) and can count incoming heals. Off by default. It reads the game's missing health
    (`UnitHealthMissing`), so it works in combat and in instances.
  - Blizzard raid and party frames (`CompactRaidFrame…`, `CompactPartyFrame…`, `CompactRaidGroup…`)
  - [Buzzard Frames](https://www.curseforge.com/wow/addons/buzzard-frames) (frames named `Buzzard…` / `BF_…`)
- **Draggable alert icon:** tracks your **target**. It lights up when your friendly target
  (including yourself, when you target yourself) can be Swiftmended, showing how long the HoT has left (their name underneath is optional, off by default).
  With no target or an enemy target it tracks **you** instead (turn off with "Track myself…" or `/sm self`).
  - Behaves like an action button:
    - **HoT time left** in the corner (can be hidden; the spirals still show).
    - **Cooldown spiral** while Swiftmend is on cooldown (the global cooldown is ignored), and the icon fades.
    - **Red tint** when the target is out of Swiftmend range.
    - **Blue tint** when you don't have the mana.
    - **Greyed out** (desaturated) when Swiftmend can't be used.
    Each can be turned off in the settings window.
  - Optional border around the icon, with adjustable thickness and colour.
  - **Overheal glow** (on by default): the icon glows while your target is missing at least the
    Swiftmend heal, so it won't overheal. Pick a style (**Glow** ring, **Proc** ability-activation
    glow, or **Pixel** lines running around the border) and a colour. It uses the same heal estimate and settings as the
    raid-frame overheal filter, and works in combat.
  - When your target has no Rejuvenation or Regrowth (or you have no target), the icon shows greyed
    out. Untick "Show greyed icon when target has no HoT" to hide it instead.
- **Works in combat.** WoW Forever uses the Midnight addon rules, which hide buffs from addons during
  combat, encounters, M+ and PvP. Swiftmender doesn't try to read them. It gives Blizzard's own aura
  display (`Blizzard_AuraContainer`) a slot that matches only Rejuvenation and Regrowth. The game then
  shows and hides the marker, spiral and timer itself. All ranks are matched, plus any spell ID the
  addon sees on a Rejuvenation or Regrowth out of combat.
  - Settings you change during combat take effect when combat ends.
  - `/sm status` shows "combat tracking: native" when this is active. On a client without the native
    aura display, it falls back to out-of-combat-only tracking.

## Install

Copy this folder into your WoW Forever AddOns folder, so that the path is
`…/AddOns/SwiftmenderForever/SwiftmenderForever.toc`. Then `/reload`.

The TOC declares `## Interface: 16001, 120105, 120100` (WoW Forever plus Midnight). If the game lists
the addon as out of date, check the client's number with `/dump select(4, GetBuildInfo())` and add it
to the `## Interface:` line.

## Usage

Type **`/sm`** (or `/swiftmender`) to open the settings window. You can also reach it from
Esc > Options > AddOns > Swiftmender Forever. The window covers the target icon (show, lock, size,
cooldown spiral and fade, range/mana/usable colouring, border thickness and colour, reset position), the raid frame markers (Blizzard and Buzzard on/off, marker icon,
HoT spiral, countdown timer, marker border and frame border with thickness and colour, size,
anchor, X/Y offset with -/+ nudge buttons) and whether to count only your own HoTs (the default).

While the window is open, every raid frame shows a preview marker, so you can see where the marker
lands as you change its size, anchor and offsets, even when nobody has a HoT.

The target icon starts **unlocked**. Drag it where you want it, then right-click it or tick
"Lock position".

### Shortcut commands

| Command | What it does |
|---|---|
| `/sm lock` / `/sm unlock` | Lock the target icon, or unlock it so you can move it |
| `/sm icon` | Turn the target icon on or off |
| `/sm iconsize <n>` | Set the target icon size (default 48) |
| `/sm fade <0-1>` | Set how faded the icon is while Swiftmend is on cooldown (default 0.35) |
| `/sm mine` | Toggle counting only the Rejuvenation and Regrowth you cast (on by default) or everyone's |
| `/sm blizzard` / `/sm buzzard` | Turn markers on or off for each raid frame addon |
| `/sm size <n>` | Set the raid frame marker size (default 14) |
| `/sm anchor <point> [x y]` | Move the marker, e.g. `/sm anchor TOPRIGHT -2 -2` |
| `/sm offset <x> <y>` | Set the marker's offset in pixels from its anchor, e.g. `/sm offset 4 -6` |
| `/sm marker` / `/sm border` | Turn the marker icon or the raid frame border on or off |
| `/sm overheal [amount\|auto]` | Turn the overheal filter on or off, or set a fixed heal amount (`auto` = tooltip estimate) |
| `/sm oncd [fade\|timer\|none]` | What markers do while Swiftmend is on cooldown (no argument cycles) |
| `/sm markerfade [0-1]` | Toggle fading markers on Swiftmend cooldown, or set the faded opacity |
| `/sm markerborder [1-10]` | Turn the marker icon's border on or off, or set its thickness |
| `/sm bordersize <1-10>` | Set the raid frame border thickness (default 2) |
| `/sm icontimer` | Show or hide the HoT time left on the target icon |
| `/sm name` | Show or hide the name under the target icon |
| `/sm swiftcd [seconds\|auto]` | Swiftmend cooldown used by the timers; `auto` learns it from the game (items and set bonuses included) |
| `/sm debug` | Show what the cooldown timer and overheal check can see (for troubleshooting) |
| `/sm health [unit]` | Show the health values the overheal check can see (default: your target) |
| `/sm self` | Turn on or off following yourself when you have no friendly target |
| `/sm glow [glow\|proc\|pixel]` | Turn the target icon's overheal glow on or off, or set its style |
| `/sm iconborder [1-10]` | Turn the target icon border on or off, or set its thickness |
| `/sm spiral` / `/sm timer` | Turn the marker's HoT duration spiral or countdown timer on or off |
| `/sm pattern add\|remove\|list <blizzard\|buzzard> <lua pattern>` | Change which frame names get markers |
| `/sm frames` | List unit frames that don't have a marker yet, to help find their names |
| `/sm legacy` | Switch to the old out-of-combat-only tracking, or back (reloads the UI) |
| `/sm scan`, `/sm status`, `/sm reset` | Rescan for frames, show the current settings, or reset to defaults |

`/sm help` lists these shortcuts in game.

### If markers don't show on Buzzard Frames

Buzzard Frames' internal frame names aren't documented. If no markers appear on them:

1. Join a group and type `/sm frames`.
2. Find the name of a Buzzard frame in the list.
3. Add its prefix, e.g. `/sm pattern add buzzard ^BuzzardRaid`.

## Releasing to CurseForge

Releases are built by [BigWigsMods/packager](https://github.com/BigWigsMods/packager) from
`.github/workflows/release.yml` whenever a tag like `v1.0.1` is pushed. One-time setup:

1. Create the project on CurseForge (game: World of Warcraft, select the Forever game version) and
   note its numeric **Project ID**.
2. Create an API token at curseforge.com > account > API tokens.
3. In this GitHub repository, go to Settings > Secrets and variables > Actions:
   - add the secret `CF_API_KEY` (the token)
   - the project ID is already in the TOC (`## X-Curse-Project-ID: 1739421`)
   - optionally add `CF_GAME_VERSIONS` (for example `12.1.5`) if the packager can't map
     `## Interface: 16001` to a CurseForge game version
4. Bump `## Version:` in the TOC, add an entry to `CHANGELOG.md`, then either run the **Release**
   workflow from the Actions tab with a version like `v1.0.1` (it creates the tag), or tag and push:
   `git tag v1.0.1 && git push origin v1.0.1`.

## Files

- `Core.lua`: settings, out-of-combat aura checks, and the event and refresh loop
- `Native.lua`: combat-safe HoT sensors built on Blizzard's native aura display
- `Overheal.lua`: the "won't overheal" marker filter and target icon glow
- `Glow.lua`: the glow styles (Glow, Proc, Pixel)
- `Frames.lua`: raid frame markers for Blizzard and Buzzard frames
- `Icon.lua`: the draggable alert icon
- `Options.lua`: slash commands
