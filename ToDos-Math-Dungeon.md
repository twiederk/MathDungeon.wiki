# Requirements

## Business
* [x] Red brick tile has an graphic error, check in wall of nether fortress
* [ ] Blaze cool down strategy: shoot quickly 4x, then pause
* [ ] Add block for nether fortress, which look similar to the one we already have
* [ ] Allay should be company and add 1 armor to player
* [ ] Add button "Starte neues generisches Spiel"
* [ ] Create world with one dungeon
  * How and where to place the entrance?
  * How to place enemies and items?

## Technical
* [x] Research on procedural dungeon creation
* [x] Do [BSP-Tutorial](https://jonoshields.com/post/bsp-dungeon/?hl=de-DE)




# To-Dos
* Script of `ProcGenWorld` must derive from `main.gd`
* Add `seed` to `ProcGenWorld` to generate the same dungeon with same seed (see Pirate game for details)
* Remove magic numbers from `Branch.split`: (see comment: `splits will be between 30% and 70%`)
* Extract if condition in separate method: `size.y >= size.x # if it is taller than it is wide`
* init TileMapLayer with grass (statically or programatically)
* `ProcGenWorld` places dungeons based on arrays returned from DungeonGenerator with offset
* Cover DungeonGenerator with unit tests





# Know-How



# Ideas
