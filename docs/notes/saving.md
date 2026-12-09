# Saving

The game saves only to memory card slot 1, through the MEMORY overlay (`BITS/MEMORY.BIN` at `0x800D5D20`). Evidence:
`docs/re-frontier.md` RE-26.

## Between levels

`main` (`0x8007A9E8`) ends a completed level (exit reason 1) with the results screen `0x8007BC74(4, 0x40)` or, on
a level whose number is a multiple of 3, `0x800412F0(4)`; both are followed by `SavePrompt` `0x80041818`.

| word | meaning |
|---|---|
| `0x800A141C` (`gp+0x744`) | save offered: 1 after a new toy or a changed coin count (results screen) or a `% 3` level; the prompt stores YES/NO here |
| `0x800C1608..0x800C1658` | the saved game state, 0x50 bytes; its word sum is the file's checksum |
| `0x800A1490` | the card screen's work area, `0x800A124C + 0x2000` |
| `0x800E5448` | the card list's selected entry: existing saves first, then new entries |
| `0x800E544C` | the card screen's mode: 0 choose, 1 load, 2 save |
| `0x800E5434` | the last card operation: 1 loaded, 3 save failed, 4 saved |

`SavePrompt`: when the word is set, load asset set `0x10`, ask `SAVE GAME?` (`0x800DC02C`, YES preselected), and on
YES run the card screen `0x800DEF6C` in save mode. The player picks an entry and confirms; `WriteSave` `0x800DEAE8`
deletes the entry if it is an existing save, then writes a new file `TOK<tokens>:<index>` holding the game state.

## Title menu

Front-end event 3 is the MEMORY CARD screen `0x800415E4`: the same `0x800DEF6C` with the word cleared, so it opens on
the load/save choice. A load (`0x800DE99C`) restores the game state and returns 1, and `main` sets `0x800A1420`.

## The file (RE-27)

`bu00:BASLUS-00893TOK<tokens>:<index>`, one block: header `0x200` (title frame, icon), `+0x200` word sum of the state,
`+0x204` the 0x50-byte state (`0x800C1608`). The title menu's first row reads CONTINUE GAME while `0x800A1420` is set;
a load sets it, `0x8007AB64` clears it with the new-game state.
