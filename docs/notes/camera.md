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
- Active: L2/R2 turn Buzz's yaw by `16*dt` while he stands, and the orbit swings behind Buzz every frame (moving:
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
