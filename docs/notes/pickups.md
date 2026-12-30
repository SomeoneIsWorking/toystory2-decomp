# Pickups

What lies in a level is the table at `*0x800BB3CC`: a count, then from +4 one 16-byte entry each: place x, y, z (world units >> 5), +0xC the object's id,
+0xD its reach (bit 0x80: can be taken). `y = 0x80000000` marks a taken or hidden one. The table is loaded with the level, so a new visit has all of
them again. `0x8007678C` tests them against Buzz each frame; ids below 0x30 are coins, for others `0x80044B5C` gives the kind from the object's type.

| kind | what it does | after leaving the level |
|---|---|---|
| coin (0x10) | `0x800B2226` + 1, at most 99; at 50 Hamm gives a token (`0x8007776C`) | gone: player start `0x800492A8` clears the count |
| 9, one of a timed challenge's five (levels 4, 5, 11, 13) | `0x800A1104` + 1, with a timer in `0x800A10C8`; the level code hides them again when the time is up | gone |
| 2, a token | its bit in `0x800C1617` + level | kept in the saved state |
| 0 battery, 3 life (at most 9), 6 and 7 weapon charges, 8, 10 power for a while, 1 and 5 timed things, 4 | at once | they come again |

Coins an enemy drops are not in the table; `0x8006DC1C` counts them the same way.

The parts of Mr. Potato Head: saved state +2 (`0x800C160A`), in play `0x800A1154`, a bit each; `0x80077D44` hides a part already brought (levels 1, 4, 7, 10,
13) and puts the powers' objects into the levels.

A lost life (`0x8007BCE4`) keeps the coins, the lost things and the table. Seen in the pause code: 7 coins and a held pad pattern give 9 lives, 5 coins the full
health.

## A character's five lost things

In the ten levels that have them (Bo Peep's sheep, the Sarge's soldiers and so on) they are actors, not entries of the table. The count is
`0x800A11F8`: 0 from the level start `0x8007BEC4`, -1 once the character has had all five. The character gives the token at exactly 5.

| level | things, seen running |
|---|---|
| 1 | type 6, places 3 to 7 of the pool |
| 2 | type 13, places 1 to 5 |

Each one's routine in the level's module (level 4: `0x800D194C`) tests flag `0x200` (Buzz touches it) and the actor's state +0x7A = `0x66`,
adds one to the count and calls the removal `0x80069488` (actor, 2), which zeroes the type +0x14 (unless +0x76 is set), the state and
the animation +0x32, clears flags 1 and 2, and takes the actor off the list `0x800B18A8`. That list, ended by 0, has only the actors near
Buzz; the main loop fills it anew each frame.
