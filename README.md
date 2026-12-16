# Stuper's Forever Addons

All 21 of my World of Warcraft Forever addons in one download. Unzip once and you have the lot. They're small, independent and only do their job when you use them. **AddonHub** puts all of them in one window, so you don't have to remember any commands.

## Install

1. Download **`StupersForeverAddons.zip`**.
2. Right-click it, choose **Extract All**, and pick this folder as the destination:
   ```
   World of Warcraft\_forever_\Interface\AddOns
   ```
   If Windows asks to replace existing files, choose **yes**. That's how updating works too.
3. **Fully restart the game.** A `/reload` isn't enough for new addons.
4. Click the **AddonHub** minimap button (a grid of colored squares) to see everything and how to use it.

### If the addons don't show up

Windows' extractor sometimes adds an extra folder, giving you something like:
```
AddOns\StupersForeverAddons\AltMail      <- wrong
AddOns\AltMail                          <- right
```
Each addon folder needs to sit **directly** inside `AddOns`. Move them up a level if needed.

### Only want some of them?

Delete the folders you don't want, or untick them in the in-game **AddOns** list on the character select screen. None of them depend on each other.

## What's included

| Addon | Version | What it does | Open with |
|---|---|---|---|
| **AddonHub** | 1.8.4 | One window for all your addons: what each does, quick-action buttons and every command. Minimap button, keybind or slash command. | `/hub` |
| **AltMail** | 1.5.0 | Mailbox side panel: click an alt to fill in their name, mass-attach bag items, quick-select by category (ore, herbs, cloth...), and route items to alts or your bank alt with **Prep mail**. | Opens at a mailbox |
| **AutoBoop** | 1.1.0 | Automatically `/boop`s friendly players as you pass them. | `/autoboop` |
| **CarrotSwap** | 1.2.0 | Puts on Carrot on a Stick when you mount and swaps your old trinket back when you dismount. Checks itself every few seconds. | `/carrot` |
| **CCCheck** | 1.0.0 | Shows which crowd control works on an NPC, on its tooltip and as icons by your target, and learns which mobs are immune. | `/cccheck` |
| **CraftCooldowns** | 1.1.0 | Tracks crafting cooldowns (Mooncloth, transmutes, Salt Shaker...) on **all** your characters and pops up at every login until you do the craft. | `/ccd` |
| **ElixirStack** | 1.0.2 | Shows which Forever flasks and elixirs stack, on item tooltips and in a planner, and learns the real rules from your own buffs. | `/stack` |
| **GuildSpamFilter** | 1.0.0 | Hides guild recruitment spam from Trade chat, with a log so you can put back anything it got wrong. | `/gspam` |
| **HDRTuner** | 1.0.0 | A window for HDR, picture and graphics console settings: sliders for HDR brightness, gamma, bloom and more, every graphics setting searchable, saved profiles and undo. | `/hdr` |
| **LevelLedger** | 1.2.0 | A ledger of every level, zone and play session: time played (exact, from `/played`, kept across logouts), XP/hour, kills, quests, deaths, **rep per hour with each faction**, and gold by source. Sortable, searchable, AutoBiographer-style table for every character. | `/ledger` |
| **PocketTimer** | 1.0.0 | Countdown timers on your screen, e.g. "5m Food". | `/timer` |
| **QuestBags** | 1.0.0 | Finds quest items in your bags and tells you which are safe to delete because their quest is done. | `/qb` |
| **QuickMacros** | 1.2.0 | Makes character macros in a click: pick a spell, pick a template (heal on mouseover, attack + `/startattack`, warrior stance swaps...), done. Heal macros can skip totems and NPCs (group members only). | `/qm` |
| **QuickTarget** | 1.1.1 | Target a player or mob by name, mark it and ping it with one button or keybind. | `/qt` |
| **ScrollReader** | 1.0.0 | *Mages:* one button or keybind that casts Comprehend Scroll on the next unread scroll in your bags. | `/scrolls` |
| **SleepingBagTimer** | 1.3.0 | Timer for the sleeping bag's Well Rested buff, a "stay in bed" banner until 3/3 stacks, and a warning before it runs out. Click the icon and the bag goes down right under you (Shift-click to place it yourself). | `/sbt` |
| **StuperCheck** | 1.1.2 | Price checks from your Auctionator scans: type `!SC <item>` or `!PC <item>` in guild, party, raid or a whisper and it posts the price with an item link and when the AH was last scanned, or `/sc <item>` to check privately. Needs Auctionator. | `/sc` |
| **StuperTranslate** | 1.3.1 | Rough English translations right under Spanish messages in party, raid, guild, whispers and /say, a window of recent ones with **Copy** buttons for Google Translate, and `/es <english>` to reply in proper Spanish. Understands gamer slang (q, xq, tmb, porfa, jaja), Mexican slang (qué onda, wey, chido, neta, no mames, aguas…) and common misspellings. | `/tr` |
| **TotemSets** | 1.1.0 | *Shamans:* shows all three totem sets at once instead of one at a time. | `/tsets` |
| **WowheadLookup** | 1.0.1 | Type or shift-click anything to get its Forever Wowhead link, ready to copy. | `/wh` |
| **ZoneNotes** | 1.1.0 | Reminder notes that pop up when you enter a zone, an Auction House city or an inn. | `/zn` |

Every addon also has its own `README.md` inside its folder with the full details and all its commands.

## Good to know

- **Class-specific:** ScrollReader only does anything on mages and TotemSets only on shamans. They're harmless on other classes.
- **Settings are kept** when you update. Your alts, notes, routes, timers, cooldowns and level history aren't touched by installing a newer zip over the old one.
- **Third-party addons aren't included.** Questie, AtlasLoot, Auctionator and the rest aren't part of this pack, but AddonHub shows them (with their commands) if you have them installed.
- **Keybinds:** AddonHub and ScrollReader can be bound under **Options > Keybindings > AddOns**.

## Updating

Download the newest `StupersForeverAddons.zip`, extract it into `AddOns` the same way, say **yes** to replacing files, and restart the game.
