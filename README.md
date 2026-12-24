# Dungeon Trace by AezCore

Recruit players, plan dungeon runs and browse raid encounters in World of Warcraft Forever. Only the person using the dashboard needs to install it.

## Install

If you used LFGTrace, remove its `LFGTrace` folder from AddOns before installing Dungeon Trace. The new dashboard starts with fresh preferences, group history, raid templates and daily Real tracking. If you already use Dungeon Trace 1.0.3, your settings and history carry over.

Choose **Install** beside Dungeon Trace in [AezCore Forever 2.0](https://github.com/Aezaris/AezCoreForever/releases/latest). To skip the optional BiS marker, clear the marker checkbox before confirming.

For a manual installation, download the Forever ZIP from this repository's Releases page. Extract the `DungeonTrace` folder into `_forever_\Interface\AddOns` and type `/reload` in-game. WoW can stay open.

## Get started

Left-click the white gate with crimson accents on your minimap or type `/dt` or `/dungeontrace`. Right-click for party status.

- **Dungeon Recruit** lets you find individual players, groups or both. Review a gear report or choose **Invite** to preview the role and dungeon whisper before confirming.
- **Raid Recruit** lets you find raid members and manage groups.
- **Whispers** shows recent messages and a sender's last known zone. Select **Location** to check for an update.
- **Guide** shows dungeon quests, raid encounters, loot, maps, weekly objectives and Real rewards.

## Optional preset comparisons

Install [Forever Leveling BiS](https://www.curseforge.com/wow/addons/forever-leveling-bis) separately for equipment comparisons. The Dungeon Trace ZIP includes an optional `ForeverLevelingBiS_Dev` folder containing only a manifest. **Its presence exposes Forever Leveling BiS development functions to all addons, even if unchecked in WoW.**

Extract this folder beside `DungeonTrace` only if you want this integration. Keep any existing copy. To opt out, omit this folder or remove only the marker you installed and type `/reload`.

See [supported Forever Leveling BiS releases](https://github.com/Aezaris/AezCoreForever/blob/main/BiS.md).
