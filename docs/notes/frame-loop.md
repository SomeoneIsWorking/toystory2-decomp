# Frame loop, resident update and the world pass

How `main` (`0x8007A9E8`) builds and shows one gameplay frame. The resident loop runs at two display fields a logic
frame.

## The deferred display `0x8003A888`

Reached through `0x80021028` once per field. It draws the OT the previous update built, in order:

1. profiler mark;
2. `0x8003DEC4(buffer)`: screen bars into the OT, the env's clear colour;
3. `0x8003E498(buffer)`, a VRAM copy (effect mode 1), or `0x8003EFD4`, OT links (mode 2); the effect runs while
   `gp+0x588 + gp+0x610 != 0`, the copy when either mode is 1;
4. `0x8002DC2C`: the colour tint into the OT (below);
5. DrawOTag of the buffer's OT head (`+0x2B4 + 0x57B * 4`, ClearOTagR);
6. the pad decode `0x8003B33C`, the buffer swap and ClearOTagR of the next buffer.

The effect and tint calls take no arguments.

### The panorama backdrop `0x8003EFD4`

Effect mode 2: the level's panorama behind the world (level index 13's city skyline). The strip is
`0x8009A688` wide and `0x8009A68C` high, cut into 64x32 SPRTs (`0x64` with SetShadeTex `0x800850A8`) linked by
AddPrim `0x80084FCC` at the draw buffer's `+0x18A0`, the first 256 columns under the texture page s16 `0x800CD2C0`
and the rest under that page + 2, each row closed by a SetDrawMode `0x80086960`. The scroll column `0x800A11C0`
follows the camera yaw `0x800A161A` (`* 0xE00 >> 13`, 256 columns a turn) unless `0x800A0CE0` is not `-0x8000`.
Each strip column is repeated every strip width from `column - scroll` while `x < 0x200` and drawn when
`x + 0x3F < 0x23F` and it meets one of the regions at `0x1F800000` (the console frame, or with `0x800A130C == 1`
the `0x800A1220` regions copied from `0x800A4398`). So retail covers columns -63..511 only.

### The tint `0x8002DC2C`

Skipped while the tint colour, s16 `0x800A1340`/`0x800A15F4`/`0x800A14D0`, is `0x80` on all three. Otherwise it
links a TILE at x 0, width `0x200` (`0x8002DC78..0x8002DCB4`), from y `0x800A14C8` to 240 when that word is
non-negative (into the OT pointer) or the whole 240 lines (into the buffer's OT head), then a DR_MODE: additive
by `(c - 0x80) * 2` when any channel is above `0x80`, else subtractive by `(0x80 - c) * 2`. Its writers are the fade
`FadeTo` `0x80077598` / `AdvanceFrame` `0x800775CC`, the level start's reset `0x8007BEC4`, the water line in
`0x80078DE0` (`0x8007954C`: the line and the area's colour) and the LEVEL03/LEVEL04_1 modules.

## The resident update

`0x8007B254` (the play loop; `0x8007B850`, the orbit camera, while `0x800A10F4` is set) ends with:

| step | what it does |
|---|---|
| `0x80078780` | logic: palette-cycle counters, timers, exit fade countdown, the fade step `0x800775CC` |
| `0x80074F80` | HUD and pause menu: logic (state machine, sound starts `0x80072C7C`) and HUD packets into the OT |
| `0x8007863C` | builds the draw list `0x800A4298` from the active list `0x800B18A8` plus the player `0x800B2188` |
| `0x80046A88` | the draw-mode packet |
| `0x8002A070` | the world pass |

The orbit update calls the pause menu `0x800742C4` after the world pass.

## The world pass `0x8002A070`

Camera into the GTE (`0x80083C84(0x1F800394)`), the 64 billboard quads of `0x800CE1B8` (`0x8001FB64`; not the sky, which is the panorama backdrop), the per-view matrix
(`0x8001E8D4(0x800A1618, 0x1F8003B4)`), visibility lists `0x80027724` (into `0x800BB4D8` and `0x800C0AB0`), world
objects `0x8002622C`, effects (`0x80044C18`, `0x80046E50`, `0x80048214`), actors `0x80025E44` (sorts the draw list,
then `0x8002518C` per actor), the VRAM probe `0x80040160`, profiler marks `0x8003E938`, DrawSync `0x80085A54`.

Besides drawing it sorts the draw list in place, poses animated actors (`0x800426E0` writes the part table
`0x800A9618`), steps the OT write cursor `0x800A151C`, consumes a streaming list (`+0x18` of the nearest area), and
calls DrawSync and GetRCnt. It links into a table the display cleared, so it rebuilds its OT entries each run.

The profiler mark `0x8003E938` reads root counter 1.

### The glow probe `0x80040160`

Its only caller is the world pass (`0x8002A7D0`). It first calls `0x80040400`, which links each light's probe
primitive into the OT under a draw environment aimed at the strip and sets the strip flag `0x800A1568 + 2 * buffer`
(s16) of the buffer `gp+0x3CC` (`0x800A10A4`) still names from the previous run. It then sets `0x800A10A4` to the buffer being built (0 for `0x801BBD28`, else 1),
and while that buffer's flag is set it StoreImages the 8x1 strip at `(0x3C0, 0x7F - 2 * buffer)`, calls
`0x80040DB4(i)` for each pixel `i` that reads `0x3E0` or `0x3C0` (the probe reached the screen: `0x80040DB4` links
light `i`'s glow quad, code `0x2C`, at the light's screen place from `0x800BEA8C`), writes `0x7FF` to all eight and
LoadImages them back. It ends by clearing the flag and the s32 `0x800A12E0 + 4 * buffer`. The strip it reads was
drawn when the deferred display drew an earlier frame's OT; nothing reaches VRAM between the start of the world pass
and the read. Lights with probes: the attract demo of Andy's House (its first 2 s) and level index 11 (id `0xC`)
throughout.

### World objects `0x8002622C(list, count, ot, pass)`

Each entry of a visibility list points at a record whose byte `+0xE` selects the draw (`& 0x6F`), byte `+0xF` its
area, and `+0x10` a group: per-buffer packet pointers at `+0x18 + buffer * 4` (buffer `0x800A11E0`), per-buffer
skip counters at `+0x26 + buffer`, and at `+0x14` the instance: position s32 `+0x00/+0x04/+0x08`, angles s16
`+0x0C/+0x0E/+0x10`, mesh pointer `+0x14` (`+0x1C` for kinds 9/0xC and 0xA). Kinds 1/4 and 9/0xC draw
through `0x800100E4`, 2 through the hierarchical drawer `0x8002AC40`, 3 through `0x8002B6F0`, 0xA through
`0x8002AC40` with a matrix scaled by s16 `+0x12` (widened by `512 / 320`) and `+0x14`. The depth bias table is `0x80097DC8`, indexed by byte `+0x12 & 0xF` (`+0x18` for
9/0xC).

`0x8002B6F0` hands a quad nearer than its fifth argument to libgte's `DivideGT4` `0x80084154`. The `DIVPOLYGON4` it passes is
`0x800CFB08`: the depth of the split, then the width `0x200` and height `0xF0` a piece must lie within, measured from the GTE's
centre. Quads farther off are linked by the drawer after the area's rectangle test.

The entries live in per-area arrays of `0x14`-byte records: cull-sphere centre s32 `+0x00/+0x04/+0x08`, radius u16
`+0x0C`, kind `+0xE`, area `+0xF`, group `+0x10`. `0x80020074(entries, view, eye)` walks them area by area (area
records of `0x34` at `0x800A8860`, byte `+0x10` the area's entry bytes) and fills `0x800BB4D8` with the visible
entries whose kind lacks `0x40` and `0x800C0AB0` with those that have it; it returns the two counts as low and high
halves. `0x80027724(count, &previousCount, list, previous)` merges each sorted list against the previous frame's
(`0x800A8C70` count `0x800A146C`, `0x800B19C8` count `0x800A14F4`): an entry that left has its packets released
through `0x80017C60` (the OT cursor `0x800A151C`), one that entered has its counters reset and packets taken by
`0x80023C14`, and the entries holding packets become the previous list.

The group's first nine s16 are the object's rotation matrix, which `0x8001F848(group)` (kinds 1/4/9/0xC with
nonzero angles) composes with the camera rotation. `0x8002DFFC(index, sx, sy, sz)`, `0x8002E2A4` and `0x8002E52C`
set it from an `AreaObjects` (`0x800A1274`: a count, then entry pointers) index: per-axis scales into instance
`+0x12/+0x14/+0x16`, then RotMatrix of the instance angles `+0x0C` into the group, each column scaled, stored
column by column. Their callers are update code (`0x80065CD0`, `0x800660B0`, `0x80066328`, `0x8005AE8C`,
`0x8006F938`, `0x80076334`..`0x8007678C`, `0x80077C68`, `0x80077D44`, `0x8007844C`, `0x8007855C`,
`0x8007D0E4`..`0x8007D4D8`).

#### How polygons are sorted

A polygon goes into one ordering-table bucket: its average depth (a quarter of `z`) plus the object's `DepthBias`
(`0x80097DC8`, sixteen words 0, 16, .. 240) indexes a table of word offsets, `StaticBuckets` `0x800B61B0` for scenery and
characters. The table has two buckets a step near the camera and about one in seven steps at depth 1000. A higher bucket
is drawn first. There is no test per pixel, so where two polygons overlap in depth the one with the nearer average covers
the other whole: a table top the feet on it, a wall the door frame before it. `0x80026D34` (list `0x800C26C8`) sorts with
`RigidBuckets` `0x800A7098`, whose buckets begin at 1000, among the farthest scenery's. That list holds large
flat walls and the frames of far furniture.

Scenery (`0x800100E4`) and character parts (`0x8001C920`, `0x8001CD34`, `0x8001D240`, `0x8001DFE4`, and `RotTransPers`
`0x80083F14` for jointed parts, called only from `0x80031A00`, `0x80031C3C`, `0x80033C58` and `0x800362C0`) project in
one unit, 32 world units, so their `z` can be compared. The second list (`0x80017FF8`) works in 128 world
units.

#### What makes an object visible

`0x80020074` runs while `AreaMode` is 1, `0x8001ECD4` otherwise; the latter reads one bit per entry (top bit first)
from `0x800B14A8 + buffer * 0x100` and ends at kind 0. Both take the camera's rotation and position in the entries'
units, and for an entry at `d` from the eye with radius `r`, turned into the view as `x, y, z`:

- the sides: `|x| <= z + r` and `|y| <= 0.75 z + r`, the console's 4:3 view. An area record whose byte `+3` is set is
  seen through its rectangle (s16 left, top, right, bottom from `+4`) and brings its own slopes (u16 `+0xC`, `+0xE`,
  1/0x4000) and matrix (`+0x14`);
- the range, on the ground, in sixteenths: `dx^2 - r^2 + dz^2 < (distance * 5 / 16)^2`, the distance `FarDistance`, or
  `NearDistance` for a kind without `0x40`; and `z - r < 4 * FarDistance`. A kind with `0x80` has the fixed range
  `0x600000` instead;
- kind 5 is hidden.

`0x8002622C` then sets `DepthLimit`, the deepest average depth (a quarter of `z`) a polygon may have: 3000 for a kind
with `0x80`, else what the world pass put there, `NearDistance` for the near list and `FarDistance` for the far one.
Both distances are 0x500 and 0x680 on most levels; level id 4 uses 0x680 and 0xC5C.

This is the title's level of detail: a wall is a coarse dark mesh of a kind with `0x80` plus tiles with the real
texture and light of a kind without it. Beyond the limit only the coarse mesh is left.

An object that drew nothing sets its group's skip counter (`+0x26` per buffer) to 1, or to 3 when it is in another area
than the camera, and is passed over that many times.

#### Polygon slots

Every polygon of a visible object holds a slot, 52 bytes in each buffer's packet array (`0x801C5A20`, `0x801E6F14`).
`0x800239F4` fills the free list `0x800BEDC0` with 0x73A of them (300 fewer on level ids 9 and 0xF), a zero after the
last; `FreeSlotCursor` and `ReleasedSlotCursor` are its two ends. With none free a polygon is not drawn and a near one
is not split. A list entry is a slot number times 13, the packet's word index; free ones are taken from the list's
start up, released ones collect from `0x800BFC36` up and `0x8002AB0C` moves them back. A split packet keeps its
children's word indices in 15 bits, so the format ends at 2520 slots. `0x80010058` and `0x800100B8` move both cursors
to the scratchpad and back (`+0x50`, `+0x4C`; the two packet arrays at `+0x44`, `+0x48`).

An object's slots are listed in a table, one halfword per polygon, at `+0x18` of its group for the buffer; the pool of
tables is `0x800A4410..0x800A7098`. A block is a used halfword, its size in halfwords, the address of the group's
pointer and the table. `0x80023C14(polygons, pointer)` takes the first fit and compacts the pool with `0x80023AE0` when
there is none; when that fails too the pointer is 0, and `0x8002622C` passes over an object without a table. Such an
object counts as entering again in the next pass, so while the pool is full it is compacted once per object left out.
When the nearer pass (`0x80026D34`, list `0x800C26C8`) began with
no free slot, the world pass ends by taking the table of that list's farthest object from it. The object is then in both
lists with no table, so the next merge gives it none and it is passed over for a frame; the frame after it counts as
entering, is given a table, and loses it again while the slots stay used up.
`0x80027724` collects the objects entering and leaving a list in two arrays of 256 on its stack, unchecked.

The static drawer halves a quad's texture coordinates past bucket offset 3072 and quarters them past 4224, when the
texture page's entry is one of the first four: the smaller copies lie at those coordinates.

### The effect pass's spinners `0x80044C18`

The effect pool `0x800BB3CC` points at a u16 count and then records of `0x10` from `+4`: position s32 `+0x00/+0x04/
+0x08`, byte `+0xC`, flags `+0xD` (bit 7 set while drawn), s16 `+0xE` (`0x7FFF`: no sprite). A record within reach of
the camera whose byte `+0xC` is below `0x30` draws a sprite; one at `0x30` or above names `AreaObjects` entry `+0xC`.
While `AlternateUpdateMode` is clear and that entry's group holds a packet for the buffer, the pass steps the
instance's angles by `ElapsedFields` times 10, `((i >> 2 & 3) * 3 + 7) * 2` and `((i & 7) + 4) * 2` (i the record's
index) and rebuilds the group matrix the way `0x8002DFFC` does: RotMatrix of the angles, columns scaled by `+0x12/
+0x14/+0x16`. The same pass steps the sprite frame counter `gp+0x898` (0..23) by `ElapsedFields`.

In Andy's House record 86 names entry `0x40` (`0x80146678`, kind `0x49`), the one moving instance of the 157 visible
(`0x8014FA24`, group `0x801AFC4C`); with two fields a frame it turns by 20/40/40.

## The camera `0x8002C848`

Leaves the camera's MATRIX at `0x1F800394` (RotMatrix of its angles, the x row widened by `512 / 320`, rows 0 and 1
scaled by the shake `gp+0x9C4`), its position at `0x1F800374..7C` and that position `>> 5` at `0x1F800384..8C`, and
publishes the angles as three s16 at `0x800A1618`. The world pass reads the matrix and the published angles (the
sky and the screen effect). `0x80065CD0` places the camera afresh; `0x80068E2C` switches its source.

## Actor and part records

The actor pool is 64 records of `0x98` at `0x800C2EA0`; slot i is bound to placement `0x800B57A8 + i * 0x20`. The
player is the same layout at `0x800B2188`. `0x8002518C` reads position s32 `+0x00/+0x04/+0x08`, angles s16
`+0x0C/+0x0E/+0x10`, model `+0x14`, animation indices s16 `+0x12/+0x16` and their 16.16 frame words `+0x18/+0x1C`.
`0x800426E0` poses the model between frame `>> 16` and the next by the low half, the last frame towards frame 0, so
a frame word turns round the animation's frame count (`+4 & 0x7FFF` of the animation header; the model table
`0x800C7268` holds one pointer per model, whose animation table starts at `+8`). `0x8006A9FC` resets an actor.

The part table `0x800A9618` holds `0x6C`-byte records: offset s32 `+0x00/+0x04/+0x08` and a rotation of nine s16 from
`+0x58`, the last word's high half another field. A model's parts run from the index its `+4` holds to the one its
`+6` holds. An actor with an animation has its parts posed in the draw; for one without (the player), its update
poses them.

## Still pictures and images

`0x8003DEC4(DRAWENV)` gives the frame's environment the background colour `0x800C1558..60` as its clear colour. The
opening legal screen leaves it at 33,33,33 and covers it with its picture (effect mode 1, `0x8003E498`).

`0x800BB0C8` points at one record per image: width and height at `+2`, `+3`, texture page `+4`, CLUT `+6`, then a u, v
pair per tile. `0x80045C2C(x, y, image, tile)` links one as a sprite in the front bucket (`+0x2BC` of the buffer);
`0x80046550(x, y, image, tile, r, g, b, blend)` as a tinted, translucent one.

The level select `0x800D9F30` (MEMORY module, level id 0x10) draws its red viewfinder with the latter: images `0x3B`
and `0x46`, four 128x128 tiles each, at x 0, 128, 256, 384 and y -8, 120.
