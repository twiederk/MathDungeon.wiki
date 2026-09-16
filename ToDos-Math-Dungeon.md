# Requirements

## Business
* [x] Change caption of button from "Neues Spiel starten" to "Neues klassisches Spiel starten"
* [x] Add nether and end portal to `ProcGenWorld`
* [ ] Place Feuerzeug
* [ ] Add enderman, ender pearl and treasure in last room of dungeon



## Technical
* [x] Remove instance vars from `DungeonCreator` (`floor_arr`, `wall_arr`)
* [x] Remove scenes and scripts from root directory (create `classic` folder and move content of static world their)
* [x] Remove magic numbers from `Branch.split`: (see comment: `splits will be between 30% and 70%`)
* [x] Extract if condition in separate method: `size.y >= size.x # if it is taller than it is wide`
* [ ] Cover DungeonGenerator with unit tests





# To-Dos
* Fix dungeon path of nether portal in nether back to proc_gen_world.
* Fix orphans in test_dungeon_generator




# Know-How



# Ideas
