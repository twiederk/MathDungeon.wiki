# Ideen

## Feedback
* Tierlabyrinth
  * TNT wegsprengen um zum Endgegner zu kommen
  * Es fehlt ein Wolf in der Eingangshalle
  * Es fehlt ein Wolf im unteren ersten Raum
  * Es fehlen Treppen
  * Wenn man ein Skelett tötet erhält man Knochen um die Wölfe zu zähmen
  * Es fehlt Baby-Zombie, 1 LP
* Zombie nur 2 LP
* Sound effekt wenn Trank getrunken wird
* Speichern und Laden von Character


## New
* Check all occurences of randi
  * `print(randi() % 50)` # Prints a random integer between 0 and 49.
  * `print(randi() % 51 + 10)` # Prints a random integer between 10 and 60
* Add DivisionWithRemainderExerciseGenerator
* Add camera border to dungeon
* items.png
* Fix image of healing potion
* Refactor Item.execute()
* Fix tile und sword in first dungeon
* Remove Antwort button from Quiz-Dialog when workaround with <enter> works


## Now
* Fix focus handling in quiz dialog
  * Check solution in Dungeon Crawler and Dialogic
* Titelscreen hinzufügen
  * Version anzeigen
* You Won hinzufügen
* Game Over hinzufügen
* Display hit animation when player or enemie gets damage
* Display hit points of player
* Display hit points of enemy
* Gegenstände (Schwert, Helm, Heiltrank) hinzufügen


## Next
* Fix offset of creatures.png
* Dungeons von Tobias nachbauen
  * Das Tierlabyrinth
  * Das Dragon-Dungeon
* Hauptmenu zum Auswählen verschiedener Dungeons
* Map Klasse als Basisklasse für Dungeons erstellen (siehe Dungeon Crawler)
* Türen hinzufügen
* Display character sheet of player


## Later
* Das Monster und der Spieler könnten sich gegenüberstehen und derjenige der Lebenspunkte verliert wird vom anderen gegen die Wand gedrängt
* Dungeon aus Textdatei erstellen
* Isometrische Ansicht
* Alle Monster vom Monster-Handbuch hinzufügen
* Alle Monster von creatures.png hinzufügen
* Add unit tests (GUT)
* Treppen hinzufügen
* Truhen hinzufügen


## Gegenstände
* Schwert =>  Schaden: 2
* Lederrüstung => Rüstung: 1
* Heiltrank => Heilt alle Lebenspunkte
* Schild => Abwehren einer Aufgabe
* Bogen => kein Schaden bei falscher Antwort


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
