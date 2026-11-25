# Requirements

## Business
* [ ] Play the game (generic part)
* [x] Display title of End in purplue
* [x] The level of armor should be armor * 2
* [x] The level of weapon should be damage * 2 - 2
* [x] Increase spawning of items
* [ ] Create skill/agent for feature plan
* [ ] Check monster and dungeon level table of D&D
* [ ] Improve graphics of stairs
* [ ] The dungeon floor should change when you get deeper into the dungeon
* [ ] The add and substraction exercises of slimes are to easy
* [ ] Add two more weapons
* [ ] The rooms are getting a little bit to large



## Technical




## To-Do
* Delete helmet_cap scene, etc
* Rename helmet.gd to armor.gd
* Add to Item class 
  * Add get_level -> int
  * Add get item_resource -> ItemResource
* Create ItemResource extends Resource with var id, name and icon_atlas and get_level(). Which is inherited by WeaponResource, ArmorResource and GoodResource
* Replace dictionary in Item- and EnemyGenerator with array
