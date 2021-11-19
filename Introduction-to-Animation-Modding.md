# Before You Start
- Download the VC++2012 32-bit Redist from [here](https://www.microsoft.com/en-us/download/details.aspx?id=30679#). You need `VSU_4\vcredist_x86.exe` from the link
- Do **NOT** modify actions which move your character (dashes, jumps, etc.) Or mod them onto abilities which don't have them
- Be careful about modifying large `.pap` files like `chara/human/c0101/animation/a0001/bt_common/resident/action.pap`. The are large files where the devs dump dozens of animations for every job. Do not replace this file unless you want to crash your game. Only modify it.

# Terminology
- `.tmb`/Timelines - these trigger animations, VFXs, and sounds. This is what is actually referenced when you activate an ability.
- `.pap`/Animations - these are triggered by `.tmb` files, and contain that actual bone movements which your character executes. If you want to edit these in programs such as 3DS Max, see [AnimAssist](https://github.com/lmcintyre/AnimAssist)
- "Modifying a file" - by this, I mean changing a single aspect of a file, while leaving it otherwise intact. For example, making the sound of "Holy" trigger a bit later
- "Replacing a file" - by this, I mean completely replacing an existing file with another one, such as replacing the "fire" animation with that of "blizzard"