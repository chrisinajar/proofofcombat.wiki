# Combat
For each attack type there are 4 stats: accuracy, damage, dodge, and damage resistance.

| Attack type | Accuracy| Damage| Dodge| Damage resistance | Valid weapons |
| --- | --- | --- |--- | --- | --- |
| Blood | Constitution | Constitution | Constitution | Willpower | Spell focus |
| Smite | Wisdom | Willpower | Wisdom | Willpower | Spell focus, melee weapon, shields |
| Cast | Wisdom | Intelligence | Wisdom | Willpower | Spell focus |
| Ranged | Dexterity | Dexterity | Dexterity | Willpower | Ranged weapons |
| Melee | Dexterity | Strength | Dexterity | Willpower | Melee weapons |

Chances to hit are determined by a roll of your accuracy stat against their dodge stat. Damage, however, takes two things into account. Firstly, there's your damage stat against their damage resistance stat, but also your weapon against their armor. If you do not have a strong enough weapon to pierce their armor then you will do very little damage regardless of your damage stat.

# Enchantments
Enchantments give you bonuses and your enemies negatives in combat.

* **Counter Spells**: Enchantments can also be canceled out with Counter Spell sources, however some enchantments require more than one counter spell to negate all of their effects. There is a predefined order in which the counters apply which can be found in code [here](https://github.com/chrisinajar/proofofcombat-server/blob/main/combat/enchantment-order.ts#L74). Some enchantment effects cannot be countered, and counter spells cancel each other out first.
* **Steal**: Enchantments with steal effects boost you by a % and then reduce the enemy values by however much it gave you. This negative is applied after all other bonuses and multipliers are added.
* **Damage constitution** and **Leach constitution** deals a % of your modified constitution as enchantment damage, and in the case of leach also heals you for that much.

Enchantments are obtained attached to items through drops from battling. A monster of a given tier can drop an item of that tier (subject to modification by special location).

Enchantments can be removed from items via the 'disenchant' option in the crafting menu, provided (and using) an amount of 'dust' equal to the tier of the item. When this is done, both the enchantment (a 'pure' enchantment, unattached to an item) and the item (a 'pure' item, without an attachment) are kept. You can have more than one of a pure enchantment; the quantity is listed in inventory lists as a suffix.

Un-enchanted items can receive an enchantment via the 'enchant' option in the crafting menu. The cost to enchant an item is dust, the quantity being the same as the tier of the item to be enchanted.

# Counterspells

Counter spells work by disabling modifiers.

Everything works by applying "modifiers" to "units". Modifiers can alter any named variable, such as strength or percentEnchantmentDamageReduction, or any other silly arbitrary thing.

All values have a starting "base value", which in most cases is 0 or 1 but for things like attributes it's also your raw stats.

Modifiers then edit those base values through 3 layers:
First, flat values are added and subtracted, this gives the "bonus value"
Next, that value is multiplied by any number of things, this gives the "multiplied value". This layer is where nearly all % buffs and debuffs are applied
Finally, flat values are added and subtracted again giving the "extra bonus" value. This layer is where "steal" is implemented, it pulls the multiplied value and applies it's changes via extra bonus. That makes order not matter, they're always symmetrical and since the steals themselves are multiplicatively stacking the maths ends up working out (distributive property?)


# Character Classes

On initial play, you will start out as an adventurer. At a certain point, you may gain a class if its requirements are fulfilled.

Characters change into the upgraded versions of a class via an in-game mechanic.

| Class Name | Attributes | Req'd Equipment | Attack Type | Note |
| --- | --- | --- | --- | --- |
| Adventurer |  |  |  | Low level |
| JackOfAllTrades | All Attributes |  |  | Special |
| Gambler | Luck |  |  |  |
| Fighter | Strength, Dexterity | Melee + Shield | Melee  |  |
| Berserker | Strength, Dexterity | Melee + Melee | Melee |  |
| Wizard | Wisdom, Intelligence | Spell + Spell | Cast |  |
| Warlock | Wisdom, Intelligence | Spell + Shield | Cast |  |
| BattleMage |  | Spell + Melee |  |  |
| Paladin | Wisdom, Willpower | Shield + Shield | Smite  |  |
| Ranger | Dexterity | Ranged | Ranged |  |
| BloodMage | Constitution |  | Blood | "Con / Ench Vamp" |
| Monk | "??? stats" | None |  |  |
| Daredevil | Luck  |  |  | Upgraded Gambler |
| Gladiator | Strength, Dexterity | Melee + Shield | Melee | Upgraded Fighter |
| Enraged Berserker | Strength, Dexterity | Melee + Melee | Melee | Upgraded Berserker |
| Master Wizard | Wisdom, Intelligence | Spell + Spell | Cast | Upgraded Wizard |
| Master Warlock | Wisdom, Intelligence | Spell + Shield | Cast | Upgraded Warlock |
| Demon Hunter |  | Spell + Melee |  | Upgraded BattleMage |
| Zealot | Wisdom, Willpower | Shield + Shield | Smite | Upgraded Paladin |
| Archer | Dexterity | Ranged | Ranged | Upgraded Ranger |
| Vampire | Constitution |  | Blood | Upgraded BloodMage |


## More soon...
Please help improve this by filling in things you know!