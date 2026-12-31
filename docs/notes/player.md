# Buzz: his update, his body, his shots

Decompiled from `SLUS_008.93` (2026-12-31). Places have 5 fraction bits and y points down; `dt` is `ElapsedFields`
`0x800A1174`; `gp` is `0x800A0CD8`. His record `Player` is `0x800B2188`.

## A logic frame (`0x8007B254`)

`GameButtonsMake` -> `PlayerUpdate` -> `CameraUpdate` -> `CameraMatrixMake(&ShownCamera)` -> actors -> `PlayerPose` -> HUD
`0x80074F80` -> the world pass `0x8002A070`. `ShownCamera` `0x800C1540` is the camera drawn: x, y, z (s32), then pitch
(down positive), yaw and roll (s16); `CameraUpdate` copies the follow or the scripted camera into it, or blends to it
while `CameraBlendFields` is above 0.

## Moving (`PlayerUpdate` `0x8004C4F8`)

| Record | |
|---|---|
| `+0x0E`, `+0x48` | the yaw he faces; the yaw wanted |
| `+0x40` | flags: 1 shown, 4 controls locked |
| `+0x68`, `+0x6C`, `+0x70` | velocity a field |
| `+0x74`, `+0x78` | the same along his heading and to its right |
| `+0x8E`, `+0x9C` | on the ground; the same kept 6 fields longer |
| `+0x90`, `+0x92` | animation; the one the sequence belongs to |

`PlayerStateBits` `gp+0x5DC` is rebuilt at its start: 1 on the ground, 2 dizzy, 4 climbing, 0x10 hanging, 0x20 falling hard, 0x40
stomping, 0x80 firing, 0x100 the first-person look, 0x200 pushing a block, 0x800 hurt, 0x10000 on a slide.

Then, unless he hangs, climbs or the like: `PlayerTurn(player, move)` and `PlayerAccelerate(player, move, speed up)`. `move` is
`{side drag, forward drag, speed-up, gravity, most, most on a slide, turn rate}`, all for `dt` fields; `most` is `0x380` on dry ground.

- `StickDirection`: the wanted yaw is the direction from the follow camera's `+0x0C`, `+0x14` to Buzz plus the stick's angle. It returns the push.
- `PlayerTurn` scales `most` by the push and turns him to the wanted yaw; more than `0x5DD` away he skids round at once.
- `PlayerAccelerate` works along the yaw he faces, so sideways speed only ever fades (`side drag`).
- `0x800489C4` moves him against the level. It takes hold of a block to push (`BlockPushed`) only while no bit of `0xFFDFE` is set.

## His body (`PlayerPose` `0x80079DD4`)

`PlayerAnimations` `0x8009DC64` has 0x14 bytes an animation: its sequence (frames, marks over `0x7F`, `0xFF` and how far back to go),
the model animation of the legs (layer 0) and of the rest (layer 1), and its rate; a negative rate is by speed. 0 runs, 1 stands,
2 and 3 jump and fall. There is no walk sideways or backwards. While `FireFields` is above 0 the rest shows animation `0x1A`, the raised
arm, by `FireAnimationFrames[FireFields / 2]`; an animation whose two layers are one stops the shot instead.

His parts are `ModelParts` `0x800A9618`, 0x6C bytes each, 0 to 22: offset at `+0` (three s32), rotation at `+0x58` (nine s16), layer
`+0x1F`. All stand in the model's own space, which is turned by his yaw + `0x800`. 0 to 5 are the legs, 6 the hips, 7 to 19 the
layer above them, 13 the chest; 14, 15 and 16 are the right arm, with the laser on 15. A part is drawn at rotation times the model's point plus
its offset, so the offset is no joint. In the model's points the chest joins the hips near (0, -208, 0) and the right arm the chest
at (-107, -318, 12); its elbow is (-129, -245, 17), its wrist (-126, -164, 18) (solved from the parts of eight poses). `LaserMuzzle` is that part's point (-0x85, -0xD3, -6).

## Shots

`PlayerFire` counts `FireFields` up from the press: the arm rises until `0xC`, where the shot leaves, and is down at `0x40`.

- `FireShot` is a ray from `0x2C00` above his place along yaw and pitch, `reach * 0x8000` long; it calls with 4. With its last argument it
  first takes the nearest shootable actor in angle, within `0x1000 << 5` and `0x300 << 5` up or down: closer than `0x80` it shoots at the actor's
  centre (pitch held to `0x40`), else it only turns him to it. The first-person look passes 0 there and its own angles. A return
  value is a ricochet, fired once more with 0.
- `WorldRay` and then `TargetRay` shorten the ray to the level and to the nearest shootable actor (`*(+0x94) + 0x1A` bit 4, `+0x6E` not
  negative), which `TargetRay` harms unless its last argument is 0.
- `FireDisc` sends a disc after the nearest enemy, or in the look after `LookTarget` (an index into `Actors`), or straight on.
