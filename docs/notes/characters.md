# Characters who call to Buzz

Every level's module calls four resident routines each frame, with the place of the character in `ActorPool` (0x98 bytes each): `HammCalls`
`0x800779C0`, `PotatoHeadCalls` `0x8007776C`, `GadgetOwnerCalls` `0x80077FF8`, and `LevelCharacterCalls` `0x8007833C` for the level's own
character (Bo Peep in Andy's House), which also takes the line.

While the actor's flags (`+0x40`) have bit 1 and no message is up (`CameraSource` bit 0), a routine takes `ElapsedFields` off its own wait word. Below zero it
plays the character's line with `PlayVoiceAt` and draws the next wait: twice a random byte plus `0x78`, 240 to 750 fields. The voice is
heard up to `0x4B000` from the camera.

Flag `0x200` is set when Buzz walks up to the actor. The routine (for the level's own character, the module) clears it, speaks
another line and opens the message with `OpenMessage` `0x80064B6C`.
