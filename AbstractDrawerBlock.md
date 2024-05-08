`AbstractDrawerBlock` allows to create a block with clickables and outlined zones.

You need to create a variable(s) for your clickable zones. In constructor you call `registerBox(CLICKABLE_ZONE, HANDLER)`.
You also need to set `drawerShape` and `shape` first will be added to your zone, when player hover crosshair on it. Second will be outline when player crosshair out of any zone.

Handler signature: `(VoxelShape, PlayerEntity, BlockState, World, BlockPos) -> Unit`

[Example](https://github.com/ScuroNeko/ScuroFurniture/blob/fabric/1.20.4/src/main/kotlin/ru/scuroneko/furniture/blocks/MedicalDrawerBlock.kt)