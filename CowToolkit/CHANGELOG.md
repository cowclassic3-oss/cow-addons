# Cow's Toolkit changelog

Every change in every version, in plain words. Download on [CurseForge](https://www.curseforge.com/projects/1790001).

## v1.8.0 (2026-12-16)

### New

- Options: New tooltip shows dropdown names that are cut short.
- Gear Swapper: New Profession Gear puts on your tool as you craft.
- Macros: New Disenchant macro that puts on your staff first.
- UI Tweaks: New Light Up Debuffs for Death Wish and Reckless Swings.
- Options: New Move mode outlines every frame to drag and nudge.
- Notifications: New Lava Jump bar that times your jumps over lava.
- EUI Enhancements: New chat line when your UI addon update breaks a feature.
- Consumables List: New Height setting, corner resize, close and minimize.
- Notifications: New Detach switches free each alert part to move alone.
- Notifications: New Timer, Count and Label sizes and timer color for icons.
- Target Debuffs: New Timer and Count size settings.
- EUI Enhancements: New Healer Mana Anchor keeps healer mana in place.
- Notifications: New Missing Buffs row asks for raid buffs and blessings.
- Consumables List: New Count Mail adds items waiting in your mail.
- Consumables List: New Raid Specific switch adds boss-only items.
- Reports: New Scale slider in the report window's title bar.
- Notifications: New Anchor To pins alerts to your Player or Target Frame.
- Notifications: New Grow setting keeps one edge of Missing Buffs in place.

### Changed

- Consumables List: Consumables is now called Consumables List.
- Consumables List: Show In is now one checklist of groups and resting.
- Consumables List: Items pick by type for your spec, keeping your adds.
- Windows: Anchor To and drag snapping now include damage meters.
- Windows: The title now sits on the frame a window grows up from.
- Group Tools: Auto Role now sets Feral bear druids to Tank.
- Quests: Item Turn-Ins now learns repeatable quests on first open.
- Target Debuffs: Debuffs on your target now show whoever cast them.
- Options: Each Lock now names the frames it locks.
- UI Tweaks: The Loot Switcher now follows the UI Tweaks Lock.
- Group Tools: Death alerts now move clear of res and summon bars.
- Macros: Cancel Buffs now also takes off Propellerstorm.
- Windows: Long report tables now scroll instead of shrinking.
- Timers: Countdowns over 5 minutes now read whole minutes, like 36m.
- Notifications: The Top Row now moves down into an empty Bottom Row.
- Batch Craft Timer: Now in UI Tweaks and sits under any cast bar.
- Options: Auto Purchase and Consumables List now sit under Automation.
- Consumables List: Each spec keeps its own list and swaps when you respec.
- Consumables List: Starting lists hold what raiders of your spec really use.

### Fixed

- Notifications: Fixed Gained alerts staying on screen until you move
- Battle Shout: Fixed groupmates listed as missing another warrior's shout
- Notifications: Fixed Low Health showing on while its card was off
- Notifications: Fixed Missing Buffs counting groupmates in another zone
- Macros: Fixed Follow picking a groupmate in another zone
- Quests: Fixed Item Turn-Ins at NPCs that show a quest list
- Item Tracker: Fixed used items reading as on cooldown in dungeons
- Notifications: Fixed alert timers ignoring Timer size and color changes
- Target Debuffs: Fixed slots for groupmates in another zone
- Target Debuffs: Fixed icons staying gray in raid boss fights
- Custom Auras: Fixed Given By alerts from givers in another zone
- Tank Cooldowns: Fixed bars from groupmates in another zone
- Group Tools: Fixed death alerts and res bars from other zones
- Chat: Fixed the same message repeating on every key press
- Gear Swapper: Fixed false swap failure warnings on a slow server
- Quests: Fixed My Quests waiting for you to press Continue
- Macros: Fixed tank shield picks favoring block chance over armor
- Macros: Fixed weapon picks ignoring set bonuses and enchants
- Gear Swapper: Fixed upgrade picks overrating crit and hit
- Rep Goal: Fixed the window showing when you're already Exalted
- UI Tweaks: Fixed a Lua error on hidden whispers in dungeons
- Consumables List: Fixed items showing while their type dropdown read None
- Consumables List: Fixed listing items your level or professions can't use yet

## v1.7.0 (2026-12-05)

### New

- Tank Cooldowns: New Name Color picker for cooldown bar names.
- Macros: New Your Pick list chooses each character's mount.

### Changed

- Notifications: Lying down now counts down to the Well-Rested refresh.
- Custom Auras: Windfury Missing shows when a shaman is in your group.
- Notifications: All timers now share one countdown format.
- Notifications: Equipped Item Tracker is now called Item Tracker.
- Item Tracker: Items with hidden cooldowns now read Hidden.
- Channel Ticks: Tick marks stay put when your channel is pushed back.
- Quests: Accept Quests and Turn In Quests now skip escort quests.

### Fixed

- Death Alerts: Fixed alerts for people already dead when you joined
- Gear Swapper: Fixed Fishing Gear losing your own gear after a ride
- Notifications: Fixed a warrior buff showing as a Drinking icon
- Notifications: Fixed the Sleeping Bag icon lagging behind you
- Custom Auras: Fixed same-name buffs joining your alert
- Custom Auras: Fixed Imbue Missing counting your old weapon buff
- Tank Cooldowns: Fixed cooldowns not sharing while your bars were off
- Announce: Fixed interrupt lines missing last names
- Battle Shout: Fixed hunters counting as missing your shout
- Battle Shout: Fixed groupmates' shouts judged by your distance
- Auto Purchase: Fixed chat lines missing the item name after login
- Tank Cooldowns: Fixed missing bars for cooldowns cast on others
- Target Debuffs: Fixed same-name debuffs counting as yours
- Notifications: Fixed buff food going unnoticed on Cyrillic clients
- Cooldown-Only Icons: Fixed Shadowmeld and Stealth gray while active
- Notifications: Fixed No Pet hidden after your demon died in a fight
- Notifications: Fixed Camp Benefits staying quiet while rested
- Macros: Fixed the Mount macro missing warlock and paladin mounts

## v1.6.1 (2026-11-27)

### Changed

- Channel Ticks: Tick marks now show on Volley, Mend Pet, Penance, Mind Sear, Starshards, Wrack, Cannibalize, Rapid Regeneration and newer bandages.
- Notifications: The Sleeping Bag icon now starts counting the moment you fall asleep and stays up until you get up.

### Fixed

- Channel Ticks: Fixed Evocation showing tick marks it does not have
- Stop at Max: Fixed an extra cooldown icon flashing up after crafting
- Stack Button: Fixed the button staying gray with partial stacks that could still be joined

## v1.6.0 (2026-11-27)

### New

- Missing Weapons: New Fishing Pole Equipped alert shows when you hold a fishing pole and have a weapon in your bags.
- Gear Swapper: New Fishing Gear option puts on your best Fishing gear when you equip a fishing pole and your own gear back when it comes off.
- Look: New Font setting lets you pick one font for all Cow's Toolkit and Cow's Summons text from the palette button.

### Changed

- Gear Swapper: A utility item worn over another one now swaps back to your normal gear in that slot.
- Group Tools: Invites from players you don't know stay quiet in chat and are left for you to answer.
- Custom Auras: Slow Falls now shows Propellerstorm from the Rusty Propeller Blade.
- Fonts: Notifications, AFK Timer and Loot Switcher now use the Look font, and a font you picked there moves over once.

### Fixed

- Group Tools: Fixed whisper invites going out again and again or into a full group
- Item Turn-Ins: Fixed My Quests not handing in while another quest addon is on
- Gear Swapper: Fixed utility items not swapping back in battlegrounds and after boss fights
- Gear Swapper: Fixed Mount Speed putting your mount gear on as a flight path lands
- Stack Button: Fixed another case of the button staying gray after mail or loot
- Fonts: Fixed Loot Switcher and Cow windows losing Expressway after a UI addon update
- Notifications: Fixed alerts and group bars not loading when your UI addon drops a font
- Rep Goal: Fixed quest rep inside a battleground taking over the window
- Low Mana: Fixed the alert not showing when the game hides your mana or in a druid form

## v1.5.1 (2026-11-21)

### Fixed

- Battle Shout: Fixed dead groupmates listed as missing the shout in dungeon fights

## v1.5.0 (2026-11-21)

### New

- UI Tweaks: New Rep Goal window shows the games and time left to Exalted while you're queued or in a battleground.
- Target Debuffs: New Fit to Frame sizes the debuff icons so a full row spans your target frame exactly, and follows it when the frame changes size.

### Changed

- Death Alerts: Sounds and names now stay quiet in battlegrounds, with a new Battlegrounds switch to turn them back on.
- Macros: Skip Unbound is now on and also skips boss loot you can still trade, so gear macros never ask to bind a weapon.
- Gear Swapper: Rusty Propeller Blade is on the Utility Items list and puts your weapons back once Propellerstorm ends.
- Gear Swapper: Utility items with no buff now show their icon and swap back to the item you wore before once used.

### Fixed

- Gear Swapper: Fixed a utility item not swapping back after you took your old one off first
- Gear Swapper: Fixed the Carrot icon and swap back missing after you used a utility trinket
- Stack Button: Fixed the button staying gray after you looted or took mail
- Custom Auras: Fixed Buff Missing showing while you had another version of that buff
- Battle Shout: Fixed groupmates listed as missing their battleground Battle Shout
- Macros: Fixed another case of extra macro copies mixing up your alts' buttons
- UI Tweaks: Fixed Reply in battlegrounds answering an old whisper
- Custom Auras: Fixed error spam during battleground fights
- UI Tweaks: Fixed Stop at Max letting added buffs and extra cooldowns onto the row
- Burst Macros: Fixed the trinket choices grayed out while you wore a carrot

## v1.4.4 (2026-11-17)

### Fixed

- Gear Swapper: Fixed swap rules putting your mount gear back after a utility item
- Gear Swapper: Fixed a utility item staying on when used right after you put it on
- Gear Swapper: Fixed a utility item skipping past the utility item you wore before it
- Item Tracker: Fixed the icon showing when nothing would be swapped back

## v1.4.3 (2026-11-17)

### Changed

- Batch Craft Timer: The batch time now counts only cast time, with no pause added between crafts.
- Notifications: Well Fed Missing now offers fishing food when it's your last XP food, then asks for stat food once you have some.
- Notifications: Sunder Count works on every class now and moved to the Combat page.
- Notifications: Item Tracker icons now hide in cities and inns.

### Fixed

- Quests: Fixed Known Choices picking the wrong answer and giving the wrong Sayge fortune
- Macros: Fixed the follow macro skipping a spirit groupmate next to your spirit
- Macros: Fixed the Fishing macro throwing Lua errors in combat or dungeons
- Notifications: Fixed Large Alert icons sliding sideways when a fight starts
- Loot Switcher: Fixed another case of the badge sitting in the middle of the screen
- Item Tracker: Fixed worn utility trinkets showing no icon with another one in your bags

## v1.4.2 (2026-11-15)

### Fixed

- Notifications: Fixed another cut-off right edge on the Battle Shout and Buff Missing borders
- Notifications: Fixed res and summon bars showing who gets it in the caster's class color

## v1.4.1 (2026-11-15)

### Fixed

- Notifications: Fixed the Battle Shout and Buff Missing icon borders cut off on the right side

## v1.4.0 (2026-11-15)

### New

- Batch Craft Timer: New Time Shown can show the time left over the whole batch time, and a Width slider sizes the bar.

### Changed

- Batch Craft Timer: The spark, text and border now match your cast bar in every style.
- Notifications: Low Shards now starts warning once you learn Drain Soul.
- Notifications: Resting at a campfire now quiets alerts like a city does, but keeps the food reminder up.

### Fixed

- Notifications: Fixed alerts showing in cities after you left a campfire

## v1.3.0 (2026-11-14)

### New

- Notifications: New Sunder Count shows how many Sunder Armors each enemy has on its nameplate, colored red to green.
- Macros: New Skill Food lets the Fishing macro eat your best fishing skill food before the lure.

### Changed

- Auto Purchase: An item with no class ticked, or a character list with no names, is now bought by nobody and shows gray.
- Gear Swapper: Each character now keeps its own Carrot trinket slot.
- Gear Swapper: Swap Rules and Utility Items now keep every setting in place, grayed out, until you add a rule or item.
- Item Tracker: Mount speed gear now shows while you ride with a faint red ring, and the ring pulses if it is still on after you get off.
- Notifications: The Welcoming Campfire timer now shows when you sit at a fire to refresh your Campfire Buffs.
- Notifications: Loss of Control and Low Health now show and play while you rest in a city or inn too.
- Setup: Turn On Recommended now leaves helpers that talk in public chat off.
- Options: The color picker now keeps your opacity when you pick a preset or type a hex color.
- Profile: The Of a Frame column now uses your FPS cap, or your frame rate when no cap is set.

### Fixed

- Death Alerts: Fixed names not showing for groupmates who die in a dungeon fight
- Death Alerts: Fixed groupmate deaths not showing while you were dead
- Keep Centered: Fixed turning it off not putting the cooldown row back after a reload
- Options: Fixed a window scale typed into its box not sticking
- Auto Purchase: Fixed Test buying your whole list again while a restock was still arriving
- Auto Purchase: Fixed restocking items that cost tokens or other currencies instead of gold
- Auto Purchase: Fixed the restock limit reminder showing on every vendor visit
- Auto Purchase: Fixed a vendor that didn't answer being blamed on full bags
- Bulk Buy: Fixed items sold in bundles rounding up past the amount you typed
- AFK Timer: Fixed the timer shortening itself after a loading screen or a fight
- AFK Timer: Fixed the timer not showing when you turn it on while already AFK
- AFK Timer: Fixed the box staying red after the timer reset
- Burst Macros: Fixed the question mark icon when every row sits behind a held key or form
- Burst Macros: Fixed Auto picking no potion when your talents were split across two trees
- Gear Swapper: Fixed mount gear not swapping back after a flight or a hearthstone
- Gear Swapper: Fixed a utility item staying on after the game crashed or disconnected
- Gear Swapper: Fixed your two-hander or off-hand not coming back after a utility item
- Gear Swapper: Fixed mount speed gear failing on a slow server or above your level
- Gear Swapper: Fixed a swap rule skipping an item the game dropped the first time
- Gear Swapper: Fixed the same missing item line repeating on every boss kill
- Gear Swapper: Fixed the upgrade icon offering armor your class can't wear
- Gear Swapper: Fixed mount gear and swap-backs picking the wrong enchanted copy of an item
- Macros: Fixed the Follow macro finding nobody to follow in a raid
- Macros: Fixed the Bars and Cancel Buffs macros not coming back after a delete
- Macros: Fixed the Fishing macro skipping a better pole on non-English clients
- Macros: Fixed the Fishing Key ignoring your Cast on Key Down setting
- Macros: Fixed an alt's bar button losing a macro another character switched off
- Macros: Fixed macros missing new-level potions, shields and poles right after a level up
- Macros: Fixed switched-off macros and extra copies staying in your macro list
- Loot Switcher: Fixed the badge jumping to the middle of the screen after a loading screen
- Notifications: Fixed another case of reminders vanishing in a sleeping bag in a dungeon
- Notifications: Fixed Well Fed and Well Rested reminders right after you reach max level
- Notifications: Fixed groupmate cast bars getting stuck on screen
- Notifications: Fixed alerts staying on screen after you turn a card off
- Notifications: Fixed Battle Shout missing a groupmate who joins during a fight
- Notifications: Fixed Loss of Control staying silent until you picked a type
- Quests: Fixed picking a second quest on a page another quest addon was answering
- Quests: Fixed Complete Quest getting pressed twice alongside another quest addon
- Quests: Fixed Best Sell Price skipping the pick when reward items were still loading

## v1.2.2 (2026-11-12)

### Fixed

- Notifications: Fixed Fully Well-Rested showing again after a loading screen

## v1.2.1 (2026-11-12)

### Changed

- Notifications: Battle Shout names now turn red at your shout's reach, 20 yards outside dungeons and 28 yards in dungeons before the pull.

### Fixed

- Item Tracker: Fixed a worn trinket showing as swap gear after you moved trinkets between slots

## v1.2.0 (2026-11-12)

### New

- Macros: New Fishing macro puts on your best pole, adds a lure and casts, its Fishing Key also catches the fish, and Shift puts your weapons back.
- Notifications: New Sleeping Bag icon in the Large Alerts row counts down to Fully Well-Rested and alerts you at three stacks.
- UI Tweaks: New Batch Craft Timer shows a bar under your cast bar with how many crafts are done and the time left, and a Lock keeps it in place.
- UI Tweaks: New Stack button on your bags and bank joins partial stacks of the same item in a few quick steps, and /cow stack does the same.

### Changed

- Map Trajectory: The map lines now turn and drift smoothly instead of stepping.
- Macros: Your macros now sit in one card per topic, each with its own on/off switch in place of Enable All.
- AFK Timer: Past zero the timer now counts up in amber, and it shortens itself when the game logs you out sooner.
- UI Tweaks: The Layout tab has clearer names, with the craft timer and distance text in one card and action bar options in another.

### Fixed

- AFK Timer: Fixed the timer running out while you fish or cast while AFK
- AFK Timer: Fixed an error popping up when you send chat messages
- Macros: Fixed weapon and shield swaps putting on worse higher-level gear
- Notifications: Fixed reminders vanishing while you sleep in a sleeping bag at camp
- Notifications: Fixed the Well Fed button not showing for buff food in your bags
- Macros: Fixed food, potion and Burst macros skipping items you just got
- Gear Swapper: Fixed spurs and riding gloves not going on when you mount
- Notifications: Fixed another Missing alert for a weapon you can't use yet
- Notifications: Fixed Well Fed Gained showing in a fight when you were already fed
- Notifications: Fixed Feign Death Resisted staying lit with the Hunter card off
- Notifications: Fixed Test Alerts showing alerts you can't get or switched off
- Item Tracker: Fixed gear you always wear showing as if it needed swapping back
- Gear Swapper: Fixed a second copy of the same ring or trinket staying in your bags
- Gear Swapper: Fixed it putting on the wrong enchanted copy of a weapon
- Gear Swapper: Fixed endless failed tries for a two-hander when your bags are full
- Notifications: Fixed far away groupmates not turning red in the Battle Shout list
- Auto Purchase: Fixed the same Maxed out or failed line repeating each time you open a vendor
- Macros: Fixed low frame rate in your first minutes after logging in
- Macros: Fixed constant stutter while your macro list is full

## v1.1.3 (2026-11-10)

### New

- Auto Purchase: New Bulk Buy lets you shift-click any vendor item and buy as many as you want, with the total cost shown first.

### Changed

- Auto Purchase: Restocking your list is now much faster when you open a vendor.

### Fixed

- Battle Shout: Fixed Elemental and Restoration shamans showing as missing the shout
- Macros: Fixed gear macros picking the worse shield or weapon on an item level tie
- Macros: Fixed the Mount macro skipping mounts in your collection
- Gear Swapper: Fixed it suggesting cloth or tiny upgrades over your rage gear
- Notifications: Fixed the Well Fed button offering sharpening stones and fishing food

## v1.1.2 (2026-11-09)

### Fixed

- Fixed another PvP Timer error with player frame buffs
- Fixed a Battle Shout error when someone got the buff

## v1.1.1 (2026-11-08)

### Changed

- The PvP Timer sits in the middle of your player frame and moves clear of your name. Pick After Name under Position to keep it beside your name.

### Fixed

- Fixed Nameplate Auras showing uneven buff rows
- Fixed the Follow macro getting blocked in combat
- Fixed a PvP Timer error when you had buffs showing
- Fixed Battle Shout names drifting off-center in combat

## v1.1.0 (2026-11-08)

### New

- A welcome window on first install turns on the helpers most players like.
- Loot Switcher warns once when you lead a group into a dungeon on Free for All.

### Changed

- Timer bars show first names and no spell name; two of the same name get a last initial.
- Item Tracker and Gear Swapper leave alone a rage chest you wear as everyday gear.
- Gear Swapper's upgrade icon shows only for a soulbound item at least 5 item levels above what you wear.
- Well Fed options stay in place at level 60, grayed out with a lock instead of hidden.

### Fixed

- Fixed res bars showing the wrong icon for druid Revive
- Fixed Battle Shout names spreading out around the icon
- Fixed Large Alert icons in a row looking different sizes
- Fixed the PvP Timer covering long names

## v1.0.0 (2026-11-07)

First release. Everything starts off, so type `/cow` and turn on what you want. Each module comes with its recommended setup, and sounds stay quiet until you pick one.

### Notifications

- Alerts with text, an icon, a sound or a spoken line, each one yours to change.
- Class alerts for hunters, warlocks and warriors, like Low Ammo and Low Shards.
- Battle Shout shows who in your party is missing it. Druids count only in Cat or Bear Form, and Instances Only keeps it to dungeons and raids.
- Everyone gets Low Health, Low Mana, Missing Weapons, Well Fed, Loss of Control and a PvP Timer.
- Target Debuffs puts a row of icons on your target frame, so you can see when Sunder Armor, Faerie Fire or your curse is missing.
- Near a campfire, one click sits you down for Camp Benefits.
- The Equipped Item Tracker shows when your trinkets and on-use gear are ready.
- Custom Auras lets you build your own alert for any buff or debuff.

### Macros

- Food, drink, potion, bandage and mount macros that always use the best item in your bags. New food and potions count the moment they arrive, from a trade, the mail, loot, a vendor or the bank.
- Druids get their forms in --Mount: Aquatic Form in water and Travel Form outdoors in combat. With Feral Swiftness, Cat Form covers indoors.
- Burst Macros put your racial, cooldowns, best damage potions and trinkets on one button. You can move potions or a trinket onto Shift, Ctrl or Alt.
- Racial macros give each of your race's racials its own button.
- --Follow follows a party member close enough to follow, healers or tanks first. When you're solo it tries your last party, even after you log out.
- --Cancel Buffs takes off Protection, slow falls, costumes and Lightheaded in one press.
- Switching a macro off stops updating it, and it's deleted only when no action bar uses it.

### Gear Swapper

- Swaps gear and trinkets for bosses, targets and zones, then swaps back when you're done.
- Riding and gathering gear goes on when you need it and comes off after.

### Auto Purchase

- Restocks your reagents, food, ammo and anything else you add as soon as you open a vendor.
- Each character keeps its own list.

### Consumables

- A raid shopping list that shows while you rest in a city, so you can stock up before you go.
- You choose what's on it and how much of each.

### Group Tools

- Auto invites with a one-click prompt, your role set from your talents, and party announcements.
- Timer bars for resurrections and summons, for tank saves like Challenging Shout and Blessing of Protection, and for any spell you add.
- When someone dies, their name shows on your party or raid frames, with its own sound for each role.

### Quests

- Accepts and hands in quests for you, and picks the right gossip line.
- Hold Shift to do it yourself.

### AFK Timer

- Counts down to the AFK logout, and one click keeps you online.

### UI Tweaks

- Small fixes for chat, looting and your action bars.
- In the chat box, Up brings back what you typed before, even after a reload.

### Cow's Summons

- For warlocks, a separate download. It shows up as a page here when you have both.
