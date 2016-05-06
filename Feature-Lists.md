## Overworld Systems ##

* The player should be able to move cardinally in any direction (up, down, left or right). Should diagonal movement be allowed?
* Note that this assumes a grid-based movement system. If the players aren't limited to moving in tile alignment, diagonal movement should not only be allowed but is mandatory.
* The player should be able to interact with the environment using at least one key - which will speak with NPCs or inspect environment objects.
* The player should have one key which calls up the in-game menu. Options should be a sub-menu of this menu, not a separate menu.

## Menu Systems ##

* Features

## Combat System ##

* Each actor has the following base stats: Vitality, Power, Potency, Dexterity, Endurance, Resistance, Awareness, Luck.
* Each actor has the following derived stats: Wounds, Armor, Damage Resistance (each damage type), Evasion, Initiative.
* Each actor has the following hidden stats: Wound Growth, as well as growth constants for each base stat.
* Each actor possesses at least one skill (Attack), and usually more.
* Each actor should be able to have individual mechanics defined above and beyond unique skill lists.
* Each actor should be able to equip items in a number of different slots. Ideally, it should be possible to define item types and slots in client code, so that different games using the engine can produce different equipment set-ups.
* ENEMY-SPECIFIC: Enemies should be able to specify at minimum two slots which can contain items of any type for use by various systems (for instance, item rewards at battle end or theft).

### Base Stats ###

* Vitality: Provides minor benefits to all damage resistances. As well, each time the actor levels up, Vitality is added to the Wound Growth hidden stat. When Wound Growth has reached a certain threshold, the actor gains a new wound.
* Power: Used to determine base damages for all physical skills.
* Potency: Used to determine base damages for all magical skills.
* Dexterity: Provides a significant bonus to accuracy with all skills, and a minor bonus to evasion chance and initiative.
* Endurance: Determines the baseline value for an actor's armor. Furthermore, provides resistance to physical damage.
* Resistance: Provides a minor bonus to an actor's armor, and primary resistance values for all non-physical damage types.
* Awareness: Provides a minor bonus to accuracy with all skills, and significantly improves both initiative and evasion chance.
* Luck: Provides minor bonuses to most chance-based or variable actions (for instance, damage rolls and hit percent, but not wounds, resistances or armor).