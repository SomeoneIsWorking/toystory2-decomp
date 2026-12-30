# Pickups

What lies in a level is the table at `*0x800BB3CC`: a count, then from +4 one 16-byte entry each: place x, y, z (world units >> 5), +0xC the object's id,
+0xD its reach (bit 0x80: can be taken). `y = 0x80000000` marks a taken or hidden one. The table is loaded with the level, so a new visit has all of
them again. `0x8007678C` tests them against Buzz each frame; ids below 0x30 are coins, for others `0x80044B5C` gives the kind from the object's type.

| kind | what it does | after leaving the level |
|---|---|---|
| coin (0x10) | `0x800B2226` + 1, at most 99; at 50 Hamm gives a token (`0x8007776C`) | gone: player start `0x800492A8` clears the count |
| 9, one of a character's five lost things | `0x800A1104` + 1; -1 while the level has not started the count; its character gives a token at 5 | gone: `0x8007BEC4` stores -1 |
| 2, a token | its bit in `0x800C1617` + level | kept in the saved state |
| 0 battery, 3 life (at most 9), 6 and 7 weapon charges, 8, 10 power for a while, 1 and 5 timed things, 4 | at once | they come again |

Coins an enemy drops are not in the table; `0x8006DC1C` counts them the same way.

The parts of Mr. Potato Head: saved state +2 (`0x800C160A`), in play `0x800A1154`, a bit each; `0x80077D44` hides a part already brought (levels 1, 4, 7, 10,
13) and puts the powers' objects into the levels.

A lost life (`0x8007BCE4`) keeps the coins, the lost things and the table. Seen in the pause code: 7 coins and a held pad pattern give 9 lives, 5 coins the full
health.

The count of lost things is stored by the level code of `LEVEL01/LEVEL1`, `LEVEL03/LEVEL1`, `LEVEL04/LEVEL` and `LEVEL05/LEVEL` in the files up to
`LEVEL10` that a scan of their instructions covered.
