### How do I gain access to the MMO Mob Permissions?
_The following commands, below are examples of **[Enabling / Disabling]** Permissions._
* **/team join mmo_mobs_admin [username]** - Will grant permissions to commands.
* **/team leave [username]** - Will revoke all permissions.

***

### MMO Mob Gamerules:
**/trigger mmo_mob_gamerule** - Toggles [on/off] Custom Mobs. Having it disabled uses servers customs mobs/vanilla and enabled uses packs.

***

### MMO Mob Create/Insert/Edit/Remove:
**/trigger mmo_create_mob** - Hold a spawn egg in your **main hand** and toggle command. Visit this [[page](https://github.com/mr-chibi/mmo_mobs/wiki/Custom-Mob-Types)] to see which spawn eggs are **required**!

**/trigger mmo_mob_insert** - whilist holding a spawn egg for the particular mob. It will inserts mob into mmo custom mobs database. Visit this [[page](https://github.com/mr-chibi/mmo_mobs/wiki/Custom-Mob-Types)] to see which spawn eggs are **required**!

**/trigger mmo_mob_edit** - Whilist holding a spawn egg it will pull up data for that mob in the database. Pages can be toggles using same command. You can delete mob off list.

**/trigger mmo_mob_remove** - Whilist holding <b>"Helmet", "Chestplate", "Leggings", or "Boots"</b> in your <b>mainhand</b> it will equip it to the mobs armor slot, but <b>if you're holding nothing</b> and do the command it <b>will empty out the handslots on the mob</b>.

***

### MMO Mob Attribute Commands:
<table width="100%" cellpadding="2" border="1">
<tr align="left">
<th>Commands</th><th>Descriptions</th></tr>

<tr align="left">
<th>/trigger mmo_mob_stats</th><td>Displays a list of mobs data.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_scale set [value]</th><td>Sets Mob Scale.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_health set [value]</th><td>Sets Mob Health.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_attack set [value]</th><td>Sets Mobs Attack Damage.</td></td></tr>

<tr align="left">
<th>/trigger mmo_mob_defense set [value]</th><td>Sets Mobs Defense.</td></td></tr>

<tr align="left">
<th>/trigger mmo_mob_defense_toughness set [value]</th><td>Sets Mobs Defense Toughness.</td></td></tr>
</table>

### MMO Mob Armor/Tool Types
<table width="100%" cellpadding="2" border="1">
<tr align="left">
<th>Commands</th><th>Descriptions</th></tr>

<tr align="left">
<th>/trigger mmo_mob_armor</th><td>Whilist holding <b>"Helmet", "Chestplate", "Leggings", or "Boots"</b> in your <b>mainhand</b> it will equip it to the mobs armor slot.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_mainhand</th><td>Whilist holding <b>Item</b> in your <b>main hand</b> it will put into mobs main hand slot.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_offhand</th><td>Whilist holding <b>Item</b> in your <b>off hand</b> it will put into mobs off hand slot.</td></tr>
</table>

### MMO Mob Armor/Tool Drops
<table width="100%" cellpadding="2" border="1">
<tr align="left">
<th>Commands</th><th>Descriptions</th></tr>

<tr align="left">
<th>/trigger mmo_mob_armordrop set [value]</th><td>Whilist holding <b>"Helmet", "Chestplate", "Leggings", or "Boots"</b> in your <b>mainhand</b> it will set drop chance for that specific armor piece.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_maindrop set [value]</th><td>Sets the value of main hand item.</td></tr>

<tr align="left">
<th>/trigger mmo_mob_offdrop set [value]</th><td>Sets the value of off hand item.</td></tr>
</table>