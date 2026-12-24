# The options and the pause menu

The options are in the saved game state (`notes/saving.md`): `MemoryFlags` `0x800C160C` (bits 0-5 the controller setup, `0x40` Camera Mode
Active, `0x80` vibration), `MusicVolume` `0x800C160D` and `EffectsVolume` `0x800C160E` (0 to 10), and the screen's centre `0x800C1610`,
`0x800C1612`. `main` stores `0xC0`, 8, 8 at its entry; `0x80078CC4` applies those of a loaded save.
`SetVolumes` `0x80073018(music, effects)` looks both up in the tables `0x8009C664` and `0x8009C684` and hands them to `0x80081368`, which sets the
CD mix (music) and the word the sound effects are scaled by.

The OPTIONS screen is MEMORY `0x800D6A74`: CONFIGURE CONTROLLER, MUSIC VOLUME, SFX VOLUME, VIBRATION (grey without a DualShock), CENTER SCREEN.

## The pause menu

`PauseMenuUpdate` `0x800742C4` reads the pad, `0x80074F80` (the HUD) draws the page. `PauseMenuPage` `0x800A1624`, `PauseMenuRow` `0x800A1564`,
both s16; the rows of a page are counted by the byte table `PauseMenuRowCounts` `0x8009D778`.

| page | rows |
|---|---|
| 0 | CONTINUE, CAMERA MODE, VOLUME CONTROL, EXIT LEVEL |
| 1 | PASSIVE CAMERA, ACTIVE CAMERA |
| 2 | SFX, BGM |
| 3 | ARE YOU SURE?: NO, YES |
| 4 | CONTINUE, EXIT GAME; Select opens it from any page |

Page 3 ends the level with exit reason 5; `gp+0x928` is 1 when it came from EXIT GAME, 0 from EXIT LEVEL. Start closes the menu on every
page. The names are lower-case strings from `0x8009C49C` on, drawn by `0x800641F0(y, text, r, g, b, side)`.
