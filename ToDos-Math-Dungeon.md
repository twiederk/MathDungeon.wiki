# Requirements

## Business
* ✅ Show defeated ender dragon as background image of high score list
* ✅ Healing Potion can't be picked up, when player has max_hit_points
* ✅ Rename dungeon Drachenhöhle to Der unterirdische Teich
* ✅ Player and companions should flip sprite in direction they move
* ✅ Achievements and Badgets
  * ✅ per 1.000 points, per Enderman, Enderdragon, Nether
  * ✅ Show a small popup or banner at the top or bottom of the screen when an achievement is unlocked.
    * ✅ "Achievement Unlocked: First Enderman Defeated!"
  * ✅ AchievementPopup (PopupPanel or TextureRect, hidden by default)
    * ✅ Show small badge icons in a corner of the HUD for recently unlocked or most important achievements.
    * ✅ AchievementBadges (HBoxContainer, below ScoreWidget)
  * ✅ Play a cheerful sound and show a simple animation (e.g., badge spinning or glowing) when an achievement is unlocked.
     * ✅ AudioStreamPlayer (for achievement sound)



## Technical



# To-Dos



# Know-How



# Ideas
* Refactor AchievementBadges scene to use static panel instead of creating the dynamically
* Use different sounds for achievements and victory
* Create and use all graphics for badgets
* Add unit test to achievement feature
* Update to Godot 4.6