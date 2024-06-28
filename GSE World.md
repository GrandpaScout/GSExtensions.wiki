[types/true]: ./Doc%20Reference.md#true
[types/string]: ./Doc%20Reference.md#string
[types/table]: ./Doc%20Reference.md#table
[types/function]: ./Doc%20Reference.md#function

# <samp>Globals</samp>

## `FIELD` <samp>WORLD_DIM</samp>
```ruby
String
```

The id of the dimension this avatar is loaded in.

&nbsp;
# <samp>WorldAPI</samp>

## `FUNCTION` <samp>newEntity</samp>
```ruby
pure function(id: String, nbt?: String): Entity
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>id</th>
> <th>nbt</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: "{}"</td>
> </tr><tr>
> <th>Description</th>
> <td>The namespaced id of the entity to create.</td>
> <td>The NBT of the entity to create.</td>
> </tr></tbody></table></samp>

Creates a new Entity object for use by scripts.

&nbsp;
## `FUNCTION` <samp>getSunAngle</samp>
```ruby
pure function(delta?: Number): Number
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>delta</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 1</td>
> </tr><tr>
> <th>Description</th>
> <td>Tick delta.</td>
> </tr></tbody></table></samp>

Gets the angle of the sun in the sky.  
0° is straight up, the angle increases as time goes forward.

&nbsp;
## `FUNCTION` <samp>getSunDir</samp>
```ruby
pure function(delta?: Number): Vector3
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>delta</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 1</td>
> </tr><tr>
> <th>Description</th>
> <td>Tick delta.</td>
> </tr></tbody></table></samp>

Gets a vector pointing in the direction of the sun, even if it is under the playable world.

&nbsp;
## `FUNCTION` <samp>getDate</samp>
```ruby
pure function(delta?: Number): Table
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>delta</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td>Default: 1</td>
> </tr><tr>
> <th>Description</th>
> <td>Tick delta.</td>
> </tr></tbody></table></samp>

Gets a simple imaginary date table based on the amount of time a world has been running.  
All units are based on Minecraft time in which 1 second is 0.27… ticks or 0.0138… real seconds.

The returned table contains the following data:  
<table><thead><tr>
<th>Key</th>
<th>Type</th>
<th>Description</th>
<th>Conversion</th>
</tr></thead><tbody><tr>
<th>millisecond</th>
<td>Integer</td>
<td>The current in-game millisecond.</td>
<td>0.0027… ticks
<br>0.000138…&nbsp;seconds</td>
</tr><tr>
<th>second</th>
<td>Integer</td>
<td>The current in-game second.</td>
<td>0.27… ticks
<br>0.0138…&nbsp;seconds</td>
</tr><tr>
<th>minute</th>
<td>Integer</td>
<td>The current in-game minute.</td>
<td>16.6… ticks
<br>0.83…&nbsp;seconds</td>
</tr><tr>
<th>hour</th>
<td>Integer</td>
<td>The current in-game hour.</td>
<td>1000 ticks
<br>50&nbsp;seconds</td>
</tr><tr>
<th>day</th>
<td>Integer</td>
<td>The current in-game day.</td>
<td>24000 ticks
<br>20&nbsp;minutes</td>
</tr><tr>
<th>year_day</th>
<td>Integer</td>
<td>The current in-game day of the current in-game year.</td>
<td>24000 ticks
<br>20&nbsp;minutes</td>
</tr><tr>
<th>year</th>
<td>Integer</td>
<td>The current in-game year.</td>
<td>8760000&nbsp;ticks
<br>5.0694…&nbsp;days</td>
</tr></tbody></table>

&nbsp;
## `FUNCTION` <samp>inBounds</samp>
```ruby
pure function(pos: Vector3, ignore_void?: Boolean): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>pos</th>
> <th>ignore_void</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The world position to check.</td>
> <td>Whether void should not count as out&#8209;of&#8209;bounds.</td>
> </tr></tbody></table></samp>

Determines if a world position is not inside block collision and is inside the playable world bounds.

If <samp>ignore_void</samp> is set, the void and areas outside the current view are considered in-bounds.

&nbsp;
## `FUNCTION` <samp>findBlock</samp>
```ruby
pure function(area_min: Vector3, area_max: Vector3, predicate: String | function(block: BlockState): Boolean? | {[String]: Boolean}): BlockState?
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>pos</th>
> <th>ignore_void</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The world position to check.</td>
> <td>Whether void should not count as out&#8209;of&#8209;bounds.</td>
> </tr></tbody></table></samp>

Finds the first block in an area that matches the given predicate.  
Returns nil if nothing valid is found.

The <samp>predicate</samp> determines which block should be found.
* If it is a [string][types/string], it will be used as a Lua Pattern to match the id of a block.  
  Succeeds if a match is found.
* If it is a [table][types/table], it will be indexed with the id of a block.  
  Succeeds if a value of `true` is found.
* If it is a [function][types/function], it is called with the argument being a block.  
  Succeeds if `true` is returned.

&nbsp;
## `FUNCTION` <samp>findBlocks</samp>
```ruby
pure function(area_min: Vector3, area_max: Vector3, predicate: String | function(block: BlockState): Boolean? | {[String]: Boolean}): BlockState[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>pos</th>
> <th>ignore_void</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The world position to check.</td>
> <td>Whether void should not count as out&#8209;of&#8209;bounds.</td>
> </tr></tbody></table></samp>

Finds every block in an area that matches the given predicate.

The <samp>predicate</samp> determines which blocks should be found.
* If it is a [string][types/string], it will be used as a Lua Pattern to match the id of a block.  
  Succeeds if a match is found.
* If it is a [table][types/table], it will be indexed with the id of a block.  
  Succeeds if a value of [<samp>true</samp>][types/true] is found.
* If it is a [function][types/function], it is called with the argument being a block.  
  Succeeds if [<samp>true</samp>][types/true] is returned.
