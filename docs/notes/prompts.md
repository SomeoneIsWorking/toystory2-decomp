# Button pictures and sprite sets

`SpriteSets` `0x800BB0C8` holds a pointer to each sprite set's record: width and height (u8, `+2`, `+3`), texture page (`+4`), CLUT (`+6`), then u, v
(u8) of each frame from `+8`. `0x80045C2C(x, y, set, frame)` draws a frame as a sprite (GP0 64h), `0x80045DD8` as a textured quad (2Ch) stretched
from 320 to the 512 columns a level and the level select are drawn in.
Sets from `0x32` on belong to the loaded module: the front end's records are replaced by the level's.

| where | picture | how |
|---|---|---|
| pause menu, signs | set `0x26`: frame 0 Triangle, 1 Cross | `~` and `@` in a string of `0x800641F0` and `0x80064058`; the sign's own Cross under its box, `0x80063AC8` |
| level card | set `0x80`: frame 0 `PRESS` and Cross in one line of 255x16, 1 `LOADING...` | `0x80045C2C` |
| title menu (MEMORY) | set `0x4B`: Square, Cross, Triangle, Circle | `2` in a string of `0x800D68E4` is Cross |
| level select, saves (MEMORY) | the font page's row at v `0x40`: Square, Cross, Triangle, Circle from u `0x40` | `BA`h, `B9`h, `B2`h, `B3`h in a string of `0x800E1984`; the page is `0x800CD310`, the CLUT `0x800CD312` + 5 |
| OPTIONS (MEMORY) | set `0x44` | `4`, `3`, `1`, `2` in a string of `0x800D6724` are frames 0 to 3 |

The title menu's set and the font page's row are the same texels.

A sign: `0x800638B4(text)` opens it (`gp+0x904` = 1 while open), `0x80063744` breaks the text into rows of 36 at `0x800CDD28`, and
`0x80064D38`, the scripted-scene step, runs it.
