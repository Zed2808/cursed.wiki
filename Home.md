# TO-DO
* Add data files to read items, characters, tiles, etc. from.
* Add map system.
    * ~~Map is multiple arrays.~~
    * ~~First array is terrain data.~~
    * ~~Second array is lists of entities on each grid space.~~
    * ~~Give player ability to move freely across the map.~~
    * Give NPCs AI to move across the map themselves.
* Keep working on inventory system.
    * Add item inventories (chests, corpses, etc).
    * ~~Add special inventory slot to hold equipped weapon.~~
    * ~~Calculate inventory weight.~~
    * ~~Add item IDs.~~
    * ~~Only add item to new slot if there's not already an item with same ID, otherwise just stack items.~~
    * ~~Implement Inventory::removeitem().~~
* Add skill system, defined in Character class.
    * All attacks are just skills granted by weapons.
    * Four weapon types (blade, blunt, pole, ranged).
        * Each weapon type his its own skill with a special damage type.
        * Specific weapon gets passed to this skill for damage calculation, etc.
* Add class system.
    * Choosing a class gives player access to class specific skills.
* Add weapon system.
    * Weapons should grant skills to be used by the player.
* Add skills system.
    * Skills menu should present all skills granted by equipped weapon & class.
* Make splash screen like way better.
* ~~Add attributes system, where health, mana, and stamina are derived from main attributes, will probably be based on systems used by Oblivion or Fallout.~~
    * ~~Main attributes: Endurance, Intelligence, Agility, Strength, Personality, Perception, Luck~~
    * ~~Derived statistics: Health, Mana, Stamina, Carry Weight~~
* ~~Add border around screen containing the GUI, including the already implemented stats.~~
* ~~Port to Windows, probably using pdcurses.~~