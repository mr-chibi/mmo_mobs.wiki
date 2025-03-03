> # How to access Admin Commands:
Grants Users Access to MMO Mob Creation Commands:
* **/team join mmo_admin [username]** - Grants MMO Admin Access.

> ## How do I revoke Admin Commands?
* Example, **/team leave Mr_Chibi[team=mmo_admin]**

> ### Mr_Chibi'sMMO Mobs [Commands] Create / Saving:
If you need see list of mobs that have custom spawning click [[Here]](https://github.com/mr-chibi/mmo_mobs/wiki/Custom-Mob-Types#required-spawn-egg-types-for-creating-mobs)!
- **/trigger mmo_create_mob** - Creates a custom mob with NoAI for player to edit depending on the spawn egg. NOT all spawn eggs apply.
- **/trigger mmo_save_mob** - Saves the mob into a custom spawn egg for player to respawn to edit for later.
- **/trigger mmo_insert_mob** - Using the **[save]** command first then, **[insert] command next** will add the custom mob into games natural spawning system as an [RNG] chance to spawn in upon getting near mobs.

> ### Mr_Chibi'sMMO Mobs Editing Mob types by toggling pages or selecting:
- **/trigger mmo_get_mob** - Selects [page] to get mobs info. (Attack, Defense, HP, Drop %, or to **[Delete]** out the database).
- **/trigger mmo_next_mob** - Toggles to the next page of mob info.
- **/trigger mmo_prev_mob** - Toggles to the previous page of mob info.

> ### Mr_Chibi'sMMO Mobs [Commands] Attributes (Hands, Attack, Armor, Health, & Scale):
_Commands for updating mobs statistics:_
- **/trigger mmo_mob_weapon** - When holding a [Block/Item/Tool] in your mainhand/offhand it will update custom mobs hands to what player is holding.
- **/trigger mmo_mob_atk** - Changes Mobs Attack Damage.
- **/trigger mmo_mob_armor** -  When holding a [Armor] such as (Boots, Leggings, Chestplate, Helmet, Skulls or Heads) or Nothing in your mainhand to update armor base.
- **/trigger mmo_mob_health** - Changes Mobs Max Health.
- **/trigger mmo_mob_scale** - Changes Mobs Scaling Size.

> ### Mr_Chibi'sMMO Mobs [Commands] Loot Table Chances:
*Drop Chances scale from 0.00 - 1.00. Hold Armor Piece to update mob drop % with command & hand/off hand items you don't need to hold items.*
- **/trigger mmo_mob_mainhand_drop** - Changes the drop % of the main hand [Item] Mob is holding.
- **/trigger mmo_mob_offhand_drop** - Changes the drop % of the off hand [Item] Mob is holding.
- **/trigger mmo_mob_armor_drop** - Changes the drop % of the Armor [Item] Mob is wearing.

> ### Mr_Chibi'sMMO Mobs [Commands] Reset:
- **/trigger mmo_mob_reset** - Resets Attributes for [HandItems, Boots, Leggings, Chestplate, Helmet, Skulls or Heads] when holding selected Item in hand and toggling command for the specific slot.