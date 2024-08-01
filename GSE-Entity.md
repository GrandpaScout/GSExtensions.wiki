[figura/entity.getlookdir]: https://wiki.figuramc.org/globals/Player/Entity#getLookDir
[figura/livingentity.gethelditem]: https://wiki.figuramc.org/globals/Player/LivingEntity#getHeldItem

# <samp>Globals</samp>

## `FIELD` <samp>entities</samp>
```ruby
EntitiesLib
```

The global variable holding [<samp>EntitiesLib</samp>](#entitieslib).

&nbsp;
# <samp>EntitiesLib</samp>

## `FUNCTION` <samp>get</samp>
```ruby
client function(uuid: String): Entity?
client function(a: Integer, b: Integer, c: Integer, d: Integer): Entity?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>uuid</th>
> <th>a</th>
> <th>b</th>
> <th>c</th>
> <th>d</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Range:&nbsp;32&#8209;bit</td>
> <td>Range:&nbsp;32&#8209;bit</td>
> <td>Range:&nbsp;32&#8209;bit</td>
> <td>Range:&nbsp;32&#8209;bit</td>
> </tr><tr>
> <th>Description</th>
> <td>A UUID4, hyphenation optional.</td>
> <td>The first integer of a 4-int UUID.</td>
> <td>The second integer of a 4-int UUID.</td>
> <td>The third integer of a 4-int UUID.</td>
> <td>The fourth integer of a 4-int UUID.</td>
> </tr></tbody></table></samp>

Attempts to find an entity in the world with the given UUID. If none is found, nothing is returned.

&nbsp;
## `FUNCTION` <samp>touching</samp>
```ruby
client function(pos: finite Vector3): Entity[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>pos</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The position to check.</td>
> </tr></tbody></table></samp>

Gets a list of all entities whose bounding boxes touch the specified position.

&nbsp;
## `FUNCTION` <samp>at</samp>
```ruby
client function(pos: finite Vector3, deviation?: finite Number): Entity?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>pos</th>
> <th>deviation</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Range: ≥0</td>
> </tr><tr>
> <th>Description</th>
> <td>The position to check.</td>
> <td>The max distance from the checked position.</td>
> </tr></tbody></table></samp>

Gets the entity whose origin is at the given position.

Due to this function's imprecise nature, a <samp>deviation</samp> value is required to make the position check slightly
more lenient. If no value is given, a value depending on how far away the checked position is from the world origin is
used. If given, this value should be extremely tiny (if no deviation is given, the largest automatic deviation possible
is <samp>0.00000000000000533</samp>)

&nbsp;
## `FUNCTION` <samp>inAABB</samp>
```ruby
client function(min: finite Vector3, max: finite Vector3): Entity[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>min</th>
> <th>max</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The minimum corner of the box.</td>
> <td>The maximum corner of the box.</td>
> </tr></tbody></table></samp>

Gets a list of entities whose bounding box touches a box in the world defined by <samp>min</samp> and <samp>max</samp>.

&nbsp;
# <samp>Entity</samp>

## `METHOD` <samp>getForward</samp>
```ruby
method(): unit Vector3
```

Alias of [<samp>:getLookDir()</samp>][figura/entity.getlookdir].

&nbsp;
## `METHOD` <samp>getRight</samp>
```ruby
method(): unit Vector3
```

Gets a vector pointing to the right of this entity's looking direction.

&nbsp;
## `METHOD` <samp>getUp</samp>
```ruby
method(): unit Vector3
```

Gets a vector pointing up relative to this entity's looking direction.

&nbsp;
## `METHOD` <samp>getLocalMatrix</samp>
```ruby
method(): Matrix4
```

Gets a matrix that converts world-space positions and directions to be relative to this entity's position and rotation.

&nbsp;
## `METHOD` <samp>getLocalVelocity</samp>
```ruby
method(): Vector3
```

Gets this entity's velocity relative to its looking direction.

&nbsp;
## `METHOD` <samp>getLocalHVelocity</samp>
```ruby
method(): Vector3
```

Gets this entity's horizontal velocity relative to its looking direciton.  
Vertical velocity is relative to the world.

&nbsp;
## `METHOD` <samp>getIntersectingBlocks</samp>
```ruby
method(collision?: boolean): BlockState[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>collision</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>Whether the more precise block-collision check should be done.</td>
> </tr></tbody></table></samp>

Gets a list of blocks this entity intersects with.

If `collision` is set, a more precise check for intersecting block collision is used instead.

&nbsp;
## `METHOD` <samp>getGroundBlocks</samp>
```ruby
method(): BlockState[]
```
> [!NOTE]  
> This function is nowhere near perfect as testing for every case of "ground" blocks would be expensive.  
> It may be changed in the future to be more precise.

Gets the list of blocks that make up the ground this entity is standing on.

This function only makes sense for entities that are affected by gravity.

&nbsp;
# <samp>LivingEntity</samp>

&nbsp;
## `METHOD` <samp>getBodyForward</samp>
```ruby
method(): unit Vector3
```

Gets a vector pointing forward relative to the body of this entity.

&nbsp;
## `METHOD` <samp>getBodyRight</samp>
```ruby
method(): unit Vector3
```

Gets a vector pointing right relative to the body of this entity.

&nbsp;
## `METHOD` <samp>getBodyUp</samp>
```ruby
pure method(): unit Vector3
```
> [!NOTE]  
> This always returns up relative to the world.  
> This function is just here to complete the set.

Gets a vector pointing up relative to the body of this entity.

&nbsp;
## `METHOD` <samp>getBodyMatrix</samp>
```ruby
method(): Matrix4
```

Gets a matrix that converts world-space positions and directions to be relative to this entity's position and body
rotation.

&nbsp;
## `METHOD` <samp>getBodyVelocity</samp>
```ruby
method(): Vector3
```

Gets the velocity of this entity relative to its body rotation.

&nbsp;
## `METHOD` <samp>getHandItem</samp>
```ruby
method(hand: "LEFT" | "RIGHT"): ItemStack
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>hand</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The hand to look in.</td>
> </tr></tbody></table></samp>

Gets the item in the given hand.

Not to be confused with [<samp>:getHeldItem()</samp>][figura/livingentity.gethelditem] which gets an item based on the
entity's "main" or "off" hand and not the "left" or "right" hand.
