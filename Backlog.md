# Ideas


## New
1. Schadensanzeige
2. Wolf läuft hinter mir her
3. Besserer Helm (hinter Enderdrache)
4. Pickup only better items
5. Spiel mit ESC beantworten (Pause Menü) 
6. Nächstes Dungeon 4 hinzufügen



## Now
* Delete Kotlin code
* Deactivate hardware acceleration for Godot on private PC
* Add missing resolutions of icon
* Bug: max_health is not set for health bar when game is loaded
* Bug: StartGuiButton was missing after being defeated by Enderdragon. Is it a timeout problem?
* Display weapon_damage and armor
* Quiz dialog should not depend on pause mode, it should have a quiz_mode flag, because pause mode is for pause menu only
* Check behavior of grap_click_focus
* Add unit tests (GUT)
  * Check damage of Enderman while carring a helmet
* Play sound when wolf is picked up: Wau
* Play sound when sword is picked up
* Play sound when enderman is defeated, look for Zelda success sound


## Next
* Better sprite for Enderdragon
* Add screenshot to readme.md
* Add more animals (armadillo, forg, pig)
* Add skeleton with helmet
* Add pause menu
* Fix damage bonus of animals
* Animals should follow the player
* You Won hinzufügen
* Display hit animation when player or enemie gets damage
* Enemy can move to catch player
* Fix focus handling in quiz dialog
  * Check solution in Dungeon Crawler and Dialogic
* Add camera border to dungeon
* Fix offset of creatures.png
* Show name of dungeon
* Dungeons von Tobias nachbauen
  * Das Tierlabyrinth
    * TNT mit Feuerzeug zünden, um Wand wegsprengen um zum Endgegner zu kommen
    * Es fehlen Treppen
    * Wenn man ein Skelett tötet erhält man Knochen um die Wölfe zu zähmen
  * Nether Dungeon
    * viele lebende Piglins mit 8 Lebenspunkten und 1 Schaden
* Lava Block => sofort tot
* Hauptmenu zum Auswählen verschiedener Dungeons
* Map Klasse als Basisklasse für Dungeons erstellen (siehe Dungeon Crawler)
* Türen hinzufügen
  * Türen sollen sich öffnen und schließen, aber nur für den Spieler
* Display character sheet of player


## Later
* Respawn killed enemies in spawn room. When enemy is killed in spawn room, it is gone.
* Provide web version
* Das Monster und der Spieler könnten sich gegenüberstehen und derjenige der Lebenspunkte verliert wird vom anderen gegen die Wand gedrängt
* Dungeon aus Textdatei erstellen
* Isometrische Ansicht
* Alle Monster vom Monster-Handbuch hinzufügen
* Alle Monster von creatures.png hinzufügen
* Treppen hinzufügen
* Truhen hinzufügen
* Schild => Abwehren einer Aufgabe
* Bogen => kein Schaden bei falscher Antwort
* Lederrüstung => Rüstung: 1


## Konsolenversion
* Bug: Kollision mit Goblin funktioniert nicht
* Tests erstellen
* Farben verwenden
* Monster als Buchstaben auf der Karte
* Eigenschaften der Monster
  * Lebenspunkte (Anzahl Aufgaben)
  * unterstützte Operatoren (+, -, *, /)
  * Zahlenbereich (1-10, 1-100, 1-1000)
  * Zeitlimit zum Antworten
