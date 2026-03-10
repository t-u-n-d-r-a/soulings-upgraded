# Roadmap

## Phase 1 - Repository bootstrap
- Create Fabric 1.21.11 project scaffold
- Add Gradle and Loom config
- Add mod metadata
- Confirm the project opens and builds

## Phase 2 - Asset migration
- Import original Soulings assets
- Archive extracted original files
- Preserve texture paths where possible

## Phase 3 - Balloon entity foundation
- Register SoulBalloonEntity
- Add variant tracking
- Add NBT save/load
- Add simple spawn path for testing

## Phase 4 - Renderer rewrite
- Add custom client renderer
- Render balloon with original textures
- Verify visibility with shaders enabled

## Phase 5 - Gameplay restoration
- Spawn balloon on death
- Store and restore player inventory
- Add ownership and interaction behavior

## Phase 6 - Cleanup and release
- Test multiplayer
- Test Iris + Photon
- Tag first release