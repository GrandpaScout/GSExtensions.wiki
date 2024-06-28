[wp/shuffle]: https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle

# <samp>tablelib</samp>

## `FUNCTION` <samp>append</samp>
```ruby
function(target: Any[], source: Any[])
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>target</th>
> <th>source</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to modify.</td>
> <td>The table to append onto the target.</td>
> </tr></tbody></table></samp>

Appends the source table to the target table.

This only works properly on sequential tables.

&nbsp;
## `FUNCTION` <samp>copy</samp>
```ruby
pure function(tbl: Table): Table
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to copy.</td>
> </tr></tbody></table></samp>

Creates a shallow copy of a table.

&nbsp;
## `FUNCTION` <samp>deepcopy</samp>
```ruby
pure function(tbl: Table, data?: Boolean): Table
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> <th>data</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The table to copy.</td>
> <td>Whether copies of some Figura userdata are also created.</td>
> </tr></tbody></table></samp>

> [!WARNING]  
> Do not use the `_DONE` parameter.

Creates a deep copy of a table. Complex table structures such as duplicate or cyclical tables are handled.

If <samp>data</samp> is set, certain Figura userdata is also handled.

&nbsp;
## `FUNCTION` <samp>isempty</samp>
```ruby
pure function(tbl: Table): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to check.</td>
> </tr></tbody></table></samp>

Checks if a table is completely empty.

&nbsp;
## `FUNCTION` <samp>inherit</samp>
```ruby
function(target: Table, source: Table, chain?: Boolean)
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>target</th>
> <th>source</th>
> <th>chain</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The table that will inherit.</td>
> <td>The table to inherit from.</td>
> <td>Whether the source table takes the target table's current inheritance.</td>
> </tr></tbody></table></samp>

Makes the target table inherit the values of the source table.

This is done through metatable manipulation and this function will overwrite the target table's <samp>__index</samp>
metamethod.

If <samp>chain</samp> is set, the source table will receive the <samp>__index</samp> of the target table first. This
will overwrite the source table's <samp>__index</samp> metamethod.  
Despite the name, it does not got up the inheritance tree and will stop at the source table.

To do something similar without modifying metatables, see [<samp>table.complete()</samp>](#function-complete)

&nbsp;
## `FUNCTION` <samp>complete</samp>
```ruby
function(target: Table, source: Table)
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>target</th>
> <th>source</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to add new keys to.</td>
> <td>The table to get new keys from.</td>
> </tr></tbody></table></samp>

Adds the keys from the source table that the target table is missing.

To do something similar with metatables, see [<samp>table.inherit()</samp>](#function-inherit).

&nbsp;
## `FUNCTION` <samp>merge</samp>
```ruby
function(target: Table, source: Table)
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>target</th>
> <th>source</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to add keys to.</td>
> <td>The table to get keys from.</td>
> </tr></tbody></table></samp>

Copies all of the keys from the source table onto the target table, replacing any duplicate keys.

&nbsp;
## `FUNCTION` <samp>shuffle</samp>
```ruby
function(tbl: Any[])
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to shuffle.</td>
> </tr></tbody></table></samp>

Performs a [Fisher-Yates shuffle][wp/shuffle] on a sequential table.

&nbsp;
## `FUNCTION` <samp>clear</samp>
```ruby
function(tbl: Table)
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to clear.</td>
> </tr></tbody></table></samp>

Removes all keys from a table.

Unless necessary, it may be more efficient to just create a new table.

&nbsp;
## `FUNCTION` <samp>size</samp>
```ruby
pure function(tbl: Table): Integer
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to get the size of.</td>
> </tr></tbody></table></samp>

Gets the number of keys in a table.

The <samp>#</samp> operator only counts sequential keys while this counts every key (including non-numerical.)

&nbsp;
## `FUNCTION` <samp>random</samp>
```ruby
function(tbl: Table): Any, Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to get a random value from.</td>
> </tr></tbody></table></samp>

Returns a random value (and key) from the table.

&nbsp;
## `FUNCTION` <samp>keys</samp>
```ruby
pure function(tbl: Table): Any[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to get the keys of.</td>
> </tr></tbody></table></samp>

Returns a list of all keys in a table.

&nbsp;
## `FUNCTION` <samp>values</samp>
```ruby
pure function(tbl: Table): Any[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to get the values of.</td>
> </tr></tbody></table></samp>

Returns a list of all values in a table.

&nbsp;
## `FUNCTION` <samp>pairs</samp>
```ruby
pure function(tbl: Table): [Any, Any][]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to get the pairs of.</td>
> </tr></tbody></table></samp>

Returns a list of all key-value pairs in a table.

&nbsp;
## `FUNCTION` <samp>reverse</samp>
```ruby
function(tbl: Any[])
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to reverse.</td>
> </tr></tbody></table></samp>

Reverses a sequential table.

&nbsp;
## `FUNCTION` <samp>reversed</samp>
```ruby
pure function(tbl: Any[]): Any[]
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to reverse.</td>
> </tr></tbody></table></samp>

Creates a reversed copy of a sequential table.

&nbsp;
## `FUNCTION` <samp>toset</samp>
```ruby
function(tbl: Any[]): {[Any]: True}
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to create a set out of.</td>
> </tr></tbody></table></samp>

Converts a sequential table to a set-like table.
