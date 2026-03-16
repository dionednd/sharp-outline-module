# Notes
This is just a simple outline effect that's sharp yet inefficient.
it uses (outline_thickness*8)*fidelity explods.
meaning if you had an outline thickness of 1 on a 240p character, you'd have 8 explods
if you had an outline thickness of 2 on a 720p character, you'd have 48 explods.
this also works for helpers and attachedchars, you just have to set the helper / attached character's map(outline_enabled) to 1.

The reason as to why the number of explods increase depending on the sprite fidelity, is to maintain consistent thickness between all characters.
