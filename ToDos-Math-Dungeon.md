# Requirements

## Business
* Clean up export on private system
* Entering nether portal through castle is to easy. Add more content to castle!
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




## Technical



# To-Dos


# Know-How



# Ideas
