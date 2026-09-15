# Ideas


## New
* Remove instance vars from `DungeonCreator` (`floor_arr`, `wall_arr`)
* Add nether and end portal to `ProcGenWorld`
* Place Feuerzeug, Enderman with Enderperal in rooms
* Each dungeon has 8 rooms, including first room and last room. Last room contains Enderman with Enderperal. Leaving 6 room to place random monsters and items
* Rename `main.gd` to `world.gd` or something similar
* Remove scenes and scripts from root directory (create `classic` folder and move content of static world their)
* Change caption of button from "Neues Spiel starten" to "Neues klassisches Spiel starten"
* Blaze cool down strategy: shoot quickly 4x, then pause
* Add block for nether fortress, which look similar to the one we already have
* Allay should be company and add 1 armor to player
* Add `seed` to `ProcGenWorld` to generate the same dungeon with same seed (see Pirate game for details)
* Remove magic numbers from `Branch.split`: (see comment: `splits will be between 30% and 70%`)
* Extract if condition in separate method: `size.y >= size.x # if it is taller than it is wide`
* Cover DungeonGenerator with unit tests
* Create path from players starting position to different dungeon entrance fields
* Add enderman, ender pearl and treasure in last room of dungeon





## Now
* Bug: missing focus on quiz 
  * Ask in Godot forum
  * Analyse focus problem with latest AI model
  * Analyse which key click removes the focus
  * Look for dirty hack (timeout)
* Allay should leave player, when passing a specific stone (see main scene)
* All enemies should have a time limit
* Add Lernwörter
* Change ground of End level to end stone (yellow)
* Add hint to hit enter when cursor is missing
* Research the learning content of the 4th elemetary class
* Count number of correct answers and add to high score



## Next
* Use procedural content creation for world
  * Init whole tilemap with grass
  * Divide world in sections
  * Place procedural crated dungeons in world
    * Create dungeons with rooms
    * Add monsters to dungeon
    * Add treasure to dungeon
  * Place Nether portal
  * Place End portal
* Add new button to start game for 4th elementary class
* Rename button "Neues Spiel" to 3rd elementary class
* Nether Festung hinzufügen
  * Wiether Skeletten (6 Leben, Division Aufgaben, 2 Schaden)
* Acient City (dunkle Stadt)
  * Warden (Wächter) (25 hit points, zeitlimit 9 sec, Multi, Plus, Minus, Geteilt Aufgaben, 4 Schaden)
* Bug: if multiple achievements are received only the one popup is display
* Change Badge for Enderman (violet colour)
* When the player travels through a portal, spawn them next to the corresponding portal in the target scene.
* Add achievement or badge for collecting all Eyes of Ender.
* Make each Enderman drop 1 Eye of Ender on defeat.
* Play sound when nether portal gets activated
* Add unit test to achievement feature
* LighterPickUp sound is played during tests
* Add quest log or simple dialog to guide the player (e.g., “Find the lighter to open the Nether portal!”).
* QuizDialog._create_exercise calls Multiplication.create_exercise without max_number parameter.
* Play animation when nether portal gets activated
* Display time passed since the high score was achieved (X years, X weeks, X days)
* Provide other companions like bear, cat, etc
* Word Problems Exercises Generator
* Sequential Challenges Exercises Generator
* Addition and substraction until 1.000
* Add animation companions
* Add animation to player
* Add animation enemies
* Add skeleton with helmet
* Door Math Puzzles: Doors require solving specific math types to unlock (addition doors, multiplication doors)
* Remove save and load game feature
* Bug: after losing a quiz by timeout no button appears
* Every enemy should have a time limit


## Later
* Plan and add character administration
  * Add a Character Selection scene for listing, creating, and deleting characters.
  * Add a Character Creation scene for customizing new characters (name, appearance, class).
  * Add a Character Profile scene to view and edit character details (optional).
  * Update the main menu to access Character Selection before starting the game.
  * Integrate character data management into `save_manager.gd` for saving/loading.
  * Character Data Process
    * Creation
      - Player uses Character Creation scene to set up a new character.
      - On confirmation, character data is saved via `save_manager.gd`.
    * Loading
      - On game start, Character Selection scene loads available characters from storage.
      - Player selects a character; data is loaded into the game session.
    * Saving
      - After character creation.
      - On game progress (level up, inventory change, quest completion).
      - On manual save (if available).
      - On game exit or scene change (auto-save).
* Animate water of underground sea
* Add all monsters of Monster-Handbuch
* Add all monsters of creatures.png
* Add stairs
* Add chests
* Add doors
* Themed Dungeons (Geometry Castle, Multiplication Maze)
* Add "You Won" screen when Enderdragon is killed
* Display hit animation when player or enemie gets damage
* Enemy can move to catch player
* Ignite TNT with lighter to blow away wall to get to final opponent
* Killing a skeleton gives you bones to tame the wolves
* Display character sheet of player
* Shield allows to get a new exercise
* Math Spell System: Cast spells by solving equations (healing spell needs addition, attack spells need multiplication)
* Add Map class as base class for dungeons (see Dungeon Crawler)
* Respawn killed enemies in spawn room. When enemy is killed in spawn room, it is gone.

