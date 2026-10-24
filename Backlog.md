# Ideas


## New
* Add different hurt sound to different enemies
* Add wood_sword with damage 1
* New character starts with wood_sword => base_damage = 0
* Display character name in character sheet
* Display companions in character sheet
* Display icons of armor and weapon in character sheet
* Display healing potions in character sheet
* Display lighter in character sheet
* Display eye of ender in character sheet




## Now
* Add strider as mount. They can be mounted when their exercise is solved.
* Analyse why Tobias displays danger of 5 in start menu? Is get_total_damage called? Get save file of tobias from private laptop.





## Next
* New game mode: "Escape out of the Dungeon". The player starts in the last room of an generated dungeon and must fight to the first room to escape the dungeon.
* New game mode: Player has 10 mins to play the game and check how many points were achieved
* New game mode: hardcore 
* Ignite TNT with lighter to blow away wall to get to final opponent
* Add minecart. The player can hop on the minecart, which then starts moving along it's track. At the end of the track the player hops off the minecart.
* Nether Festung hinzufügen
  * Wiether Skeletten (6 Leben, Division Aufgaben, 2 Schaden)
* Acient City (dunkle Stadt)
  * Warden (Wächter) (25 hit points, zeitlimit 9 sec, Multi, Plus, Minus, Geteilt Aufgaben, 4 Schaden)
* Bug: Surprise attack from front can happen, when player attacks more from top
* Better hurt sound
* Sort highscores by score or answers, put buttons on to of each column
* Display fireworks when player is in top three of Highscore
* Create DiktatExerciseGenerator, which creates a Lückentext
* Move `Character.hit_points` to `GameSession`
* Animals should walk around (see bats in ActionRPG)
* Bug: Loot drop for patrolling enemies does not work. `PatrollingEnemy does` not forward `defeated`. `WorldLevel._setup_signals()` only looks at direct children.
* Add the title of the dungeon to display message of the achievement
* Add answer, that allows to generate another question from `GermanWordFormExerciseGenerator` or `EnglishVocabularyExerciseGenerator`
* Add settings/control screen, explaining key controls
* Procedural content generation
  * Place lighter randomly in `ProGenWorld`
  * Spawn enemies outside of dungeon.
  * Add animals to `DungeonGenerator`
  * Add water tile to `DungeonGenerator`
  * Place enemies near doors of room that the player can't neak by. Create Branch.get_doors() method.
  * Create Branch.is_in_room() method to validate if position is a valid coordinte in room.
  * Create path from players starting position to different dungeon entrance fields
  * Fix dungeon path of nether portal in nether back to proc_gen_world.


## Later
* Add world in RPG setting (tileset, player, enemies)
* Badge of conquered dungeon looks cool, other badge look bad. Maybe just change background.
* Badge of eye of ender are all the same
* "Wall" in Nether fortress is irritating, also you can walk to the ghasts now
* Research the learning content of the 4th elemetary class
* Allay should leave player, when passing a specific stone (see main scene)
* Bug: if multiple achievements are received only the one popup is display
* Play sound when nether portal gets activated
* Add unit test to achievement feature
* LighterPickUp sound is played during tests
* QuizDialog._create_exercise calls Multiplication.create_exercise without max_number parameter.
* Play animation when nether portal gets activated
* Display time passed since the high score was achieved (X years, X weeks, X days)
* Sequential Challenges Exercises Generator
* Provide other companions like bear, cat, etc
* Add animation companions
* Add animation to player
* Add animation enemies
* Add skeleton with helmet
* Door Math Puzzles: Doors require solving specific math types to unlock (addition doors, multiplication doors)
* Add credits screen.
* Add overview map
* Add Warden with 30 hit points.
* Provide more healing potions at hard difficulty level
* Character can meet other characters in game, which the became selectable in character list
* Add server to store high scores, that player can compare their stores with other players around the world.
* Add tutorial. Start with hin how to move character
* Fix warnings shown by GUT. Caused by `test_healing_potion.test_execute_heal_player`, because sound resources aren't release fast enough in execution via console.
* Animate water of underground sea
* Add all monsters of Monster-Handbuch
* Add all monsters of creatures.png
* Add stairs
* Add chests
* Add doors
* Themed Dungeons (Geometry Castle, Multiplication Maze)
* Enemy can move to catch player
* Killing a skeleton gives you bones to tame the wolves
* Shield allows to get a new exercise
* Math Spell System: Cast spells by solving equations (healing spell needs addition, attack spells need multiplication)

