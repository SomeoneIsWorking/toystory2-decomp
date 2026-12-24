# The camera and its controls

Decompiled from `SLUS_008.93` (2026-12-15). Angles are 12-bit (`0x1000` a turn); `ElapsedFields` `0x800A1174` is the
fields per logic frame (`dt`); `gp` is `0x800A0CD8`.

## Who runs which camera

`CameraUpdate` `0x80068E2C`, once a logic frame: while `CameraSource` `0x800B2256` bit 0 is clear the follow camera
`0x800BA048` is shown and updated by `FollowCameraTarget` `0x80067440` (or `LookCameraUpdate` `0x80066328` while
`0x800A11F4` is set, the first-person look); with bit 0 set the scripted camera `0x800B2228` is shown and the
follow target still updates behind it. The follow target is the only caller pair of `0x80067440`
(`0x80068FF8`, `0x800691A8`).

## The follow camera's turn (`0x80067440`, `a0 = 0x800BA048`)

- Orbit yaw is `+0x28` (`0x800BA070`), orbit elevation `+0x2E` (`0x800BA076`), Buzz's yaw `0x800B2196`.
- Camera Mode is bit `0x40` of the byte `MemoryFlags` `0x800C160C` (`lbu` + `andi 0x40` at `0x80067688`,
  `0x80067898`, `0x80067DE8`): set is Active, clear is Passive.
- Passive: `GameButtons` `0x800A15BC` L2 (`0x100`) adds `16*dt` to the orbit yaw, R2 (`0x200`) subtracts `16*dt`.
  Standing still the turn also stores `0x42` in the idle counter `gp+0x654` (`0x800A132C`); moving, L2 is ignored
  while `gp+0x6F8` (`0x800A13D0`) has a bit of `9` and R2 while it has a bit of `10`. Past `0xEF` idle fields the
  camera swings behind Buzz (`10*dt` a frame).
- Active: L2/R2 turn Buzz's yaw by `16*dt` while he stands, L2 subtracting and R2 adding, the other way round from Passive, and the orbit swings behind Buzz every frame (moving:
  `dyaw*dt/0x54`, or `/0xC0` with `0x800A1578` set; standing: a ramp from `gp+0x644`).
- "Standing" is `|0x800B21F0| < 4`, `|0x800B21F8| < 4`, `0x800A10A0 == 0` and `0x800B2224 != 0`, or
  `0x800A1244 > 0` with `0x800B2218 == 0xF`; otherwise the moving branch runs.
- Elevation has no player control: obstacle avoidance (`+0x32` bits 2/3) moves it within `-0x200..0x300`, and
  every update without those bits returns it to `0x40` by `8*dt`.

## The sticks

The pad decode `0x8003AC58`'s analog arm writes `StickX` `0x800A1314` / `StickY` `0x800A1318` (`(byte-0x80)*0x100`,
y up positive) from the stick `StickSelect` `0x800A0CF8` names: bits 0-1 the x stick, 2-3 the y stick, 0 the left,
1 the right, 2 whichever passes the threshold. The word is 0 in the image and the only stores to it
(`0x8003AE5C`, `0x8003AF18`, `0x8003B118`, `0x8003B1D4`) sit inside the select-2 arm, so retail only ever reads
the left stick. Its readers are the movement `0x800494DC` and the look camera `0x80066328`, which turns at
`x*x >> 22` (`0x100` full tilt, under 9 none). The right stick moves no camera in retail.

## The first-person look (`0x80066328`)

`LookState` `0x800A11F4` (`gp+0x51C`): the player update `0x8004C4F8` sets 3 on a fresh `GameButtons` `0x400`
(L1) press when nothing else blocks it; the look update makes it 4 in the same call, L1 again makes it 5, and 5
puts the follow camera back and stores 0 (`LookCameraLeave` `0x800660B0` does the same from outside; `0x8006AF10` and
`0x80076528` store 5 while it is nonzero). While looking, each update shows three `AreaObjects` entries at Buzz's eye (`0x3000` above his
origin): `AreaObjectScale` `0x8002DFFC(i, 0x800, 0x800, 0x800)`, position `0x8002E920`, angles `0x8002E2A4`.
Leaving scales them by 0, which stores world-object kind 5 at entry `+0xE`, a kind `0x8002622C` draws nothing for.

- `0x2D` is turned by Buzz's yaw and the look pitch: the translucent visor reflection over the whole view.
- `0x2E` is turned by the lagging look angles `gp+0x424`/`gp+0x418` plus a bob from `gp+0x96C`: the helmet rim
  along the bottom of the screen.
- `0x2F` is turned the same way with half the bob: Buzz's arm.

The crosshair is an effect record (`0x8006DB0C(.., 8, 5)`, kept in `gp+0x8E8`), not an area object. Identified
2026-12-16 by hiding each entry in turn in Andy's House.

`LookLocked` `0x800A10CC` (`gp+0x3F4`): a press of R1 (`0x800`) sets it while there is a target, another press takes the next target
of the list `0x800C2AE0`, any direction clears it. While set, the yaw and pitch go to the target by a quarter of the way a field.

The angles: the turn speeds `gp+0x848` (yaw) and `gp+0x850` (pitch) follow the stick, up to `0x200`. A sixteenth of each, a field, goes to
Buzz's yaw `0x800B2196` (rising is right) and to the pitch, the follow camera's word `+0xC` (`0x800BA054`, rising is down: the stick's up looks down), held in
`200..0x720` with `0x400` added. The view shown, `+0x20` (pitch) and `+0x22` (yaw), eases after them by an eighth of the
way a field, and is also the direction the laser is fired in.

## Controls

`GameButtonsMake` `0x800734DC` makes `GameButtons` from the pad word `PadPressed`: the low 12 bits as they are, then `0x8000` fire, `0x4000`
jump and `0x2000` spin through row `MemoryFlags & 0x3F` of `ButtonSetups` `0x8009D61C`, eight rows of three pad masks (fire, jump,
spin). Row 0 is Square, Cross, Circle. The OPTIONS page CONFIGURE CONTROLLER (MEMORY `0x800D6A74`) steps the row with left and right.

- Fire (`0x8004A4C8`): a press shoots; held past `0xC` fields it charges, full at `0x40`, and letting go shoots the charged one.
- Spin (`0x8004AB78`): the same shape, charged at `0x3C`; in the air (`0x8004A978`) it stomps.
- L1 and L2, R2: the look and the turn above. R1 outside the look only shows the status display (`0x80074F80`).
- Triangle is read by no player code. Menus read `PadPressed` itself: Cross confirms, Triangle goes back; on the pause
  menu (`0x800742C4`) Start closes it and Select opens its "exit game" page.
