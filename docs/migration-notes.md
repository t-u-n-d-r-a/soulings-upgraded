# Migration Notes

## Preserved from original Soulings
- Balloon concept
- Death variants
- Original texture art
- General soul storage/retrieval gameplay

## Replaced from original Soulings
- Invisible allay render trick
- Held-item based balloon rendering
- Shader-fragile visual path

## Main reason for rewrite
The original visual method works without shaders, but the balloon and glow disappear with shader packs like Photon. The upgraded version will use a real entity renderer instead.