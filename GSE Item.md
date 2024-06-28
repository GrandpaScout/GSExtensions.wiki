[types/true]: ./Doc%20Reference.md#true
[types/false]: ./Doc%20Reference.md#false

# <samp>Globals</samp>

## `FIELD` <samp>ITEM_AIR</samp>
```ruby
ItemStack
```
An air item for convenience.

&nbsp;
## `FIELD` <samp>itemstacks</samp>
```ruby
ItemStacksLib
```
The global variable holding [<samp>ItemStacksLib</samp>](#itemstackslib).

&nbsp;
# <samp>ItemStacksLib</samp>

## `FUNCTION` <samp>stack</samp>
```ruby
pure function(item1: ItemStack, item2?: ItemStack): ItemStack, ItemStack?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>item1</th>
> <th>item2</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The first item stack.</td>
> <td>The second item stack.<br>If this is missing, the function's unstacking method will be performed instead.</td>
> </tr></tbody></table></samp>

Attempts to stack or unstack item stacks based on the item stack(s) given.  
All returned item stacks are copies of the original item stacks.

If two item stacks that match are given, they will be stacked to their max stack limit. Any remainder will be returned
as a second item stack.

If only one item stack is given and it is stacked over its max stack limit, a full stack will be pulled out of it and
any remainder will be returned as a second item stack.

If two item stacks that do not match are given, they are returned in the same order they were given with no change.

If only one item stack is given and it is not overstacked, it is returned with no change.

&nbsp;
## `FUNCTION` <samp>stack</samp>
```ruby
pure function(item: ItemStack, state?: Boolean): ItemStack
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>item</th>
> <th>state</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The item stack to set or remove the glint from.</td>
> <td>Whether the glint should exist or not.</td>
> </tr></tbody></table></samp>

Returns a copy of the given item stack with the enchantment glint applied ([<samp>true</samp>][types/true]) or removed
([<samp>false</samp>][types/false]).

Items that have the enchantment glint by default cannot have it removed.

&nbsp;
# <samp>ItemStack</samp>

## `METHOD` <samp>hasItemTag</samp>
```ruby
pure method(tag: String): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tag</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The tag to check for.</td>
> </tr></tbody></table></samp>
Checks if this item has the given item tag.

&nbsp;
## `METHOD` <samp>isEmpty</samp>
```ruby
pure method(): Boolean
```
Checks if this item stack is empty.

&nbsp;
## `METHOD` <samp>getPredicateValue</samp>
```ruby
method(predicate: String, ent?: LivingEntity): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>predicate</th>
> <th>ent</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The item to run the predicate on.</td>
> <td>The entity to use for context.</td>
> </tr></tbody></table></samp>

> [!WARNING]  
> Due to limitations in Figura, some predicate results may be inaccurate.
> 
> Always make sure the predicate you are checking makes sense.  
> (I.e. A fishing rod that isn't in the player's hand cannot be cast.)

Gets the result of running an item predicate on the given item and entity.  
Some predicates require the entity holding the item for more context.
