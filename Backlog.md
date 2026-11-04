# Ideas

## New




## Now
* Support longer names for highscores
* Kugelfisch: 1 LP, zahlen bis 50, Addition und Subtraktion
* Research about game assets created by AI
* More firework
* Display message when fireworks appears
* Show character image on character sheet
* Add static version of woodland mansion to proc_gen_world
* Redesign start_menu. Think about order of buttons. Think about player configuring his run.
* Add option to leave a quiz
* New game mode: "Escape out of the Dungeon". The player starts in the last room of an generated dungeon and must fight to the first room to escape the dungeon.
* New game mode: hardcore
* Add strider as mount. They can be mounted when their exercise is solved.
* Add minecart. The player can hop on the minecart, which then starts moving along it's track. At the end of the track the player hops off the minecart.
* Nether Festung hinzufügen
  * Wiether Skeletten (6 Leben, Division Aufgaben, 2 Schaden)
* Acient City (dunkle Stadt)
  * Warden (Wächter) (25 hit points, zeitlimit 9 sec, Multi, Plus, Minus, Geteilt Aufgaben, 4 Schaden)
* Add settings/control screen, explaining key controls
* Sort highscores by score or answers, put buttons on to of each column



## Next
* Why is the divisor often 1 or 2, like 52 : 2 or 48 : 1?
* Patrolling Vindicator should face in walking direction
* Zombie Piglin attack player, when he kills an Zombie Piglin
* Ignite TNT with lighter to blow away wall to get to final opponent
* Bug: Surprise attack from front can happen, when player attacks more from top
* Create DiktatExerciseGenerator, which creates a Lückentext
* Move `Character.hit_points` to `GameSession`
* Animals should walk around (see bats in ActionRPG)
* Bug: Loot drop for patrolling enemies does not work. `PatrollingEnemy does` not forward `defeated`. `WorldLevel._setup_signals()` only looks at direct children.
* Add the title of the dungeon to display message of the achievement
* Add answer, that allows to generate another question from `GermanWordFormExerciseGenerator` or `EnglishVocabularyExerciseGenerator`
* Procedural content generation
  * Place lighter randomly in `ProGenWorld`
  * Spawn enemies outside of dungeon.
  * Add animals to `DungeonGenerator`
  * Add water tile to `DungeonGenerator`
  * Place enemies near doors of room that the player can't neak by. Create Branch.get_doors() method.
  * Create Branch.is_in_room() method to validate if position is a valid coordinte in room.
  * Create path from players starting position to different dungeon entrance fields




## Later
* Add world in RPG setting (tileset, player, enemies)
* Badge of conquered dungeon looks cool, other badge look bad. Maybe just change background.
* Badge of eye of ender are all the same
* "Wall" in Nether fortress is irritating, also you can walk to the ghasts now => 2 block passages, instead of 1 block passages
* Research the learning content of the 4th elemetary class
* Allay should leave player, when passing a specific stone (see main scene)
* Play sound when nether portal gets activated
* Sound are played during tests
* QuizDialog._create_exercise calls Multiplication.create_exercise without max_number parameter.
* Play animation when nether portal gets activated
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

