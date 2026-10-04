# Requirements

## Business
* [ ] Allay should be company and add 1 armor to player
* [ ] Add corners to portrait
* [ ] Shorten trousers in portrait



## Technical
* [ ] Redesign companions. Remove coupling between companions and scene. Remove dependency from get_total_damage to root node.



# To-Dos
* Refactorings:
  * [ ] Extract _setup_companion to separate class
  * [ ] Use lookup table for scene names to avoid: `var scene_path := "res://companions/%s.tscn" % companion_type.to_snake_case()`
  * [x] Rename companion_types to companion




