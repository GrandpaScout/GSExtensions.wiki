[mc/armor.defense]: https://minecraft.wiki/w/Armor#Defense_points
[mc/armor.toughness]: https://minecraft.wiki/w/Armor#Armor_toughness
[mc/ench.breach]: https://minecraft.wiki/w/Breach
[mc/armor.epf]: https://minecraft.wiki/w/Armor#Enchantments
[mc/effect.res]: https://minecraft.wiki/w/Resistance

# <samp>Globals</samp>

## `FIELD` <samp>gseutil</samp>
```ruby
UtilLib
```

The global variable holding [<samp>UtilLib</samp>](#utillib).

&nbsp;
# <samp>UtilLib</samp>

## `FUNCTION` <samp>calculateDamage</samp>
```ruby
pure function(dmg: Number, armor?: Number, toughness?: Number, breach?: Integer, epf?: Integer, res?: Integer): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>dmg</th>
> <th>armor</th>
> <th>toughness</th>
> <th>breach</th>
> <th>epf</th>
> <th>res</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Range:&nbsp;32&#8209;bit<br>&nbsp;</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;30]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;20]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;7]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;20]</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;5]</td>
> </tr><tr>
> <th>Description</th>
> <td>The amount of damage dealt.</td>
> <td>The [armor][mc/armor.defense] amount of the target.</td>
> <td>The toughness amount of the target.</td>
> <td>The breach enchantment level of the attacker.</td>
> <td>The enchantment protection factor of the target.</td>
> <td>The resistance effect level of the target.</td>
> </tr></tbody></table></samp>

Calculates the damage that would be taken with all of the provided parameters.

The parameters used are (in order):
* The [armor level][mc/armor.defense] of the target.
* The [armor toughness][mc/armor.toughness] of the target.
* The [breach enchantment level][mc/ench.breach] of the attacker.
* The [enchantment protection factor][mc/armor.epf] of the target.
* The [resistance effect level][mc/effect.res] of the target.

[<samp>gseutil.getProtectionValues()</samp>](#function-getprotectionvalues) can be used with a target and the damage
type done to that target to generate protection values for this function to calculate with.

&nbsp;
## `FUNCTION` <samp>getProtectionValues</samp>
```ruby
pure function(target: ItemStack | LivingEntity, dmgmask?: Integer | String, breach?: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>target</th>
> <th>dmgmask</th>
> <th>breach</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default:&nbsp;"GENERIC"</td>
> <td>Default:&nbsp;0<br>Range:&nbsp;[0,&nbsp;7]</td>
> </tr><tr>
> <th>Description</th>
> <td>The target hit by the damage.</td>
> <td>The bitmask for the properties of the damage done to the target.</td>
> <td>The breach enchantment level of the attacker.</td>
> </tr></tbody></table></samp>

Determines the values that protect a target from the damage properties defined by <samp>dmgmask</samp>.

The following values are valid for <samp>dmgmask</samp>:  
(Negated modifiers have higher priority than added modifiers.)
<table><thead><tr>
<th>Value</th>
<th>Bits</th>
<th>Description</th>
<th>Modifiers</th>
</tr></thead><tbody><tr>
<th><samp>0</samp></th>
<td><samp>0000&nbsp;0000</samp></td>
<td>Generic untyped damage.
<br>This damage type also defines the standard protection modifiers for all damage types unless negated.</td>
<td>

```diff
+ Armor
+ Protection
+ Resistance
```
</td>
</tr><tr>
<th><samp>1</samp></th>
<td><samp>----&nbsp;---1</samp></td>
<td>Generic fire damage.</td>
<td>

```diff
+ Fire Protection
+ Fire Resistance
```
</td>
</tr><tr>
<th><samp>2</samp></th>
<td><samp>----&nbsp;--1-</samp></td>
<td>Generic blast damage.</td>
<td>

```diff
+ Blast Protection
```
</td>
</tr><tr>
<th><samp>4</samp></th>
<td><samp>----&nbsp;-1--</samp></td>
<td>Generic projectile damage.</td>
<td>

```diff
+ Projectile Protection
```
</td>
</tr><tr>
<th><samp>8</samp></th>
<td><samp>----&nbsp;1---</samp></td>
<td>Generic fall damage.</td>
<td>

```diff
+ Feather Falling
```
</td>
</tr><tr>
<th><samp>16</samp></th>
<td><samp>---1&nbsp;----</samp></td>
<td>Piercing untyped damage.
<br>Ignores standard armor protection.</td>
<td>

```diff
- Armor
```
</td>
</tr><tr>
<th><samp>32</samp></th>
<td><samp>--1-&nbsp;----</samp></td>
<td>Nullifying untyped damage.
<br>Ignores armor enchantments.</td>
<td>

```diff
- Protection
- Fire Protection
- Blast Protection
- Projectile Protection
- Feather Falling
```
</td>
</tr><tr>
<th><samp>64</samp></th>
<td><samp>-1--&nbsp;----</samp></td>
<td>Unstoppable untyped damage.
<br>Ignores potion effects.</td>
<td>

```diff
- Resistance
- Fire Resistance
```
</td>
</tr></tbody></table>

&nbsp;  
The following mask aliases are valid for <samp>dmgmask</samp>:  
(Negated modifiers have higher priority than added modifiers.)
<table><thead><tr>
<th>Alias</th>
<th>Bits</th>
<th>Description</th>
<th>Modifiers</th>
</tr></thead><tbody><tr>
<th><samp>GENERIC</samp></th>
<td><samp>0000&nbsp;0000</samp></td>
<td>Generic untyped damage.
<br>Used by:

> <samp>cactus, falling_anvil, falling_block, falling_stalactite, lightning_bolt, mob_attack, mob_attack_no_aggro,
> player_attack, sting, sweet_berry_bush, thorns</samp></td>
<td>

```diff
+ Armor
+ Protection
+ Resistance
```
</td>
</tr><tr>
<th><samp>FIRE</samp></th>
<td><samp>0000&nbsp;0001</samp></td>
<td>Generic fire damage.
<br>Used by:

> <samp>hot_floor, in_fire, lava</samp></td>
<td>

```diff
+ Fire Protection
+ Fire Resistance
```
</td>
</tr><tr>
<th><samp>BLAST</samp></th>
<td><samp>0000&nbsp;0010</samp></td>
<td>Generic blast damage.
<br>Used by:

> <samp>bad_respawn_point, explosion, fireworks, player_explosion</samp></td>
<td>

```diff
+ Blast Protection
```
</td>
</tr><tr>
<th><samp>PROJECTILE</samp></th>
<td><samp>0000&nbsp;0100</samp></td>
<td>Generic projectile damage.
<br>Used by:

> <samp>arrow, mob_projectile, thrown, trident, wither_skull</samp></td>
<td>

```diff
+ Projectile Protection
```
</td>
</tr><tr>
<th><samp>FALL</samp></th>
<td><samp>0001&nbsp;1000</samp></td>
<td>Piercing fall damage.
<br>Used by:

> <samp>fall, stalagmite</samp></td>
<td>

```diff
- Armor
+ Feather Falling
```
</td>
</tr><tr>
<th><samp>FIREBALL</samp></th>
<td><samp>0000&nbsp;0101</samp></td>
<td>Generic fire projectile damage.
<br>Used by:

> <samp>fireball, unattributed_fireball</samp></td>
<td>

```diff
+ Fire Protection
+ Fire Resistance
+ Projectile Protection
```
</td>
</tr><tr>
<th><samp>IGNORE_ARMOR</samp></th>
<td><samp>0001&nbsp;0000</samp></td>
<td>Piercing untyped damage.
<br>Used by:

> <samp>cramming, dragon_breath, drown fly_into_wall, freeze, generic, in_wall, indirect_magic, magic, outside_border,
> wither</samp></td>
<td>

```diff
- Armor
```
</td>
</tr><tr>
<th><samp>ON_FIRE</samp></th>
<td><samp>0001&nbsp;0001</samp></td>
<td>Piercing fire damage.
<br>Used by:

> <samp>on_fire</samp></td>
<td>

```diff
- Armor
+ Fire Protection
+ Fire Resistance
```
</td>
</tr><tr>
<th><samp>SONIC</samp></th>
<td><samp>0011&nbsp;0000</samp></td>
<td>Nullifying piercing untyped damage.
<br>Used by:

> <samp>sonic_boom</samp></td>
<td>

```diff
- Armor
- Protection
- Fire Protection
- Blast Protection
- Projectile Protection
- Feather Falling
```
</td>
</tr><tr>
<th><samp>IGNORE_ALL</samp></th>
<td><samp>0111&nbsp;0000</samp></td>
<td>Unstoppable nullifying piercing untyped damage.
<br>Used by:

> <samp>generic_kill, starve, out_of_world</samp></td>
<td>

```diff
- Armor
- Protection
- Fire Protection
- Blast Protection
- Projectile Protection
- Feather Falling
- Resistance
- Fire Resistance
```
</td>
</tr></tbody></table>
