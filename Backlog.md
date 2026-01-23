# Ideas

## New
* Quest 1: Open the Nether Portal
  * Add a variable to track if the lighter is found (e.g., PlayerStats.has_lighter).
  * Place the lighter as a collectible item in the Overworld.
  * Make the Nether portal inactive/closed at the start.
  * When the player enters the portal area with the lighter, activate the Nether portal (visual/sound feedback).
  * When the player travels through a portal, spawn them next to the corresponding portal in the target scene.
  
* Quest 2: Collect Eyes of Ender & Defeat the Enderdragon
  * Add PlayerStats.eyes_of_ender to count collected Eyes.
  * Ensure PlayerStats.reset() sets eyes_of_ender to 0.
  * Make each Enderman drop 1 Eye of Ender on defeat.
  * Increment the Eye of Ender count in the player’s inventory when collected.
  * Display the number of Eyes of Ender in the UI (e.g., HUD or inventory).
  * Add more Endermen to the Nether scene so the total available is at least 12.
  * Create an End scene (similar to main/nether scenes).
  * Place the Enderdragon in the End scene as the final boss.
  * Show a "You Won!" screen and summary when the Enderdragon is defeated.
  
* Optional Polish
  * Add quest log or simple dialog to guide the player (e.g., “Find the lighter to open the Nether portal!”).
  * Add portal activation animation or sound.
  * Add achievement or badge for collecting all Eyes of Ender.

* Achievements and Badgets
  * Show a small popup or banner at the top or bottom of the screen when an achievement is unlocked.
    * "Achievement Unlocked: First Enderman Defeated!", "Defeat 10 Endermen: 3/10"
  * AchievementPopup (PopupPanel or TextureRect, hidden by default)
    * Show small badge icons in a corner of the HUD for recently unlocked or most important achievements.
    * AchievementBadges (HBoxContainer, below ScoreWidget)
  * Play a cheerful sound and show a simple animation (e.g., badge spinning or glowing) when an achievement is unlocked.
     * AudioStreamPlayer (for achievement sound)

## Now


## Next
* Word Problems Exercises Generator
* Sequential Challenges Exercises Generator
* Addition and substraction until 1.000
* Add animation companions
* Add animation to player
* Add animation enemies
* Add more animals (armadillo, forg, pig)
* Add skeleton with helmet
* Door Math Puzzles: Doors require solving specific math types to unlock (addition doors, multiplication doors)
* Remove save and load game feature
* Bug: after losing a quiz by timeout no button appears
* Better sprite for Enderdragon
* Every enemy should have a time limit


## Later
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

