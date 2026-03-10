# Architecture

## Original Soulings approach
- Uses data/resource driven behavior
- Spawns an invisible allay
- Renders the balloon as a held item model
- Uses text_display and brightness tricks

## Problems with the original approach
- Invisible entity held-item rendering is fragile with shaders
- Brightness-based visuals can fail under shader packs
- Hard to extend and debug

## New approach
- Register a dedicated SoulBalloonEntity
- Render it with a dedicated Fabric client renderer
- Select textures by death variant
- Store owner and inventory data on the entity
- Keep original textures and sounds where possible