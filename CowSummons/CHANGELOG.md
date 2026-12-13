# Cow's Summons changelog

Every change in every version, in plain words. Download on [CurseForge](https://www.curseforge.com/projects/1790013).

## v1.1.0 (2026-11-27)

### New

- Look: New Font setting lets you pick the font for all Cow's Summons text from the palette button.

### Fixed

- Options: Fixed the window text failing to load when your UI addon drops a font

## v1.0.4 (2026-11-14)

### Changed

- Addon Check: Both lines now name Cow's Summons the same way.
- Other Warlocks: Only warlocks with Cow's Summons show who they're summoning.

### Fixed

- Options: Fixed a window scale typed into its box not sticking
- Summon List: Fixed the list not moving when the target frame it sits on shows or hides
- Summon List: Fixed the unseen list catching your clicks during combat
- Summon List: Fixed names dropping off the list after a group change in a fight
- Summon List: Fixed list updates between warlocks getting lost during combat
- Addon Check: Fixed a warlock listed without Summons after a mid-fight join
- Request Glow: Fixed accented city names getting cut mid-letter

## v1.0.3 (2026-11-09)

### Fixed

- Fixed a summon glow error with player frame buffs

## v1.0.2 (2026-11-08)

### Fixed

- Fixed a summon glow error on some party and raid frames

## v1.0.1 (2026-11-07)

First release. Type `/csum` to set it up. For warlocks, it turns on once you learn Ritual of Summoning at level 20.

### Summon List

- Anyone who starts a party or raid message with "123" or "sum" goes on the list, and whispers count too. You pick the trigger words.
- Left-click a name to summon them, right-click to take them off. Clicking while you channel does nothing, so spam-clicking never breaks the ritual.
- Each name shows where it stands: summoning, pending with a timer, declined or offline. People drop off once they accept or leave the group.
- Warlocks who ask go to the top, so they can help summon sooner.
- The window grows to fit everyone and stays out of sight in combat. Lock keeps it in place.

### Request Glow

- Whoever asks glows on your party or raid frames for 30 seconds, with their message, so you see them without reading chat.
- A sound or a spoken line can go with it.

### Announce

- When you start a summon, your group is told who you're summoning, and that person gets a whisper with where you are. You can change both messages.
- Your Soul Shard count sits at the top of the list.

### Other Warlocks

- You see who other warlocks in your group are summoning, even ones without Cow's Summons, so two of you don't summon the same person.
- Warlocks who both have it share whisper requests too.

### Portal of Summoning

- When a warlock in your group builds a Portal of Summoning, the list opens for everyone with Cow's Summons in the same zone, any class.
- Click a name to target them, then click the portal. Your group sees who you're bringing, so two helpers don't pick the same person.
