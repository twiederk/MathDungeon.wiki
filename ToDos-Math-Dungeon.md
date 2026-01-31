# Requirements

## Business
* ✅ Show defeated ender dragon as background image of high score list
* ✅ Healing Potion can't be picked up, when player has max_hit_points
* ✅ Rename dungeon Drachenhöhle to Der unterirdische Teich
* ✅ Player and companions should flip sprite in direction they move
* Achievements and Badgets
  * per 1.000 points, per Enderman, Enderdragon, Nether
  * Show a small popup or banner at the top or bottom of the screen when an achievement is unlocked.
    * "Achievement Unlocked: First Enderman Defeated!", "Defeat 10 Endermen: 3/10"
  * AchievementPopup (PopupPanel or TextureRect, hidden by default)
    * Show small badge icons in a corner of the HUD for recently unlocked or most important achievements.
    * AchievementBadges (HBoxContainer, below ScoreWidget)
  * Play a cheerful sound and show a simple animation (e.g., badge spinning or glowing) when an achievement is unlocked.
     * AudioStreamPlayer (for achievement sound)



## Technical



# To-Dos
- [x] Project opens without errors in Godot Editor
- [x] Review project.godot
- [x] Review quiz_dialog.gd
- [x] Review player_stats.godot
- [x] Review main.tscn, nether.tscn, end.tscn
- [ ] Review achievement_manager.gd
- [ ] Review achievement_badges.gd
- [ ] Review achievement_popup.gd
- [ ] Review Main._ready()
- [ ] Achievement popup appears when unlocking score milestones
- [ ] Achievement popup appears when defeating Enderman
- [ ] Achievement popup appears when defeating Enderdragon  
- [ ] Achievement popup appears when entering Nether
- [ ] Sound plays on achievement unlock
- [ ] Badges display in UI
- [ ] Badge animation plays on new unlock
- [ ] Achievements persist after closing and reopening game
- [ ] Multiple achievements queue properly in popup
- [ ] UI elements work in all three scenes (main, nether, end)


# Know-How



# Ideas
