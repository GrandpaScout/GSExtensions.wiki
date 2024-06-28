[lua/next]: https://www.lua.org/manual/5.2/manual.html#pdf-next
[lua/pairs]: https://www.lua.org/manual/5.2/manual.html#pdf-pairs
[lua/ipairs]: https://www.lua.org/manual/5.2/manual.html#pdf-ipairs

> [!IMPORTANT]  
> The GSE Common is required for some extensions to function!
> 
> Extensions that require it will mention so in an important alert at the top of its page.

# <samp>GSECommon</samp>
GSE Common is a set of common functions that extensions may use multiple times to avoid duplicate code.

You can also make use of the common functions in your own code.

&nbsp;
## `FUNCTION` <samp>enum</samp>
```ruby
function(tbl: Table): Table
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to create an enum from.</td>
> </tr></tbody></table></samp>

Creates an enum from the given table.

The table passed in to this function contains the internal data of this enum while the value returned by the function is
an enum proxy that uses the internal data as reference.

Enums come with support for [<samp>pairs()</samp>][lua/pairs] and [<samp>ipairs()</samp>][lua/ipairs] built-in as they
supply custom-built iterators for those functions to use. ([<samp>.enum_next()</samp>](#function-enum_next) and
[<samp>.enum_iter()</samp>](#function-enum_iter))

&nbsp;
## `FUNCTION` <samp>enumcopy</samp>
```ruby
function(tbl: Table): Table
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The table to create an enum from.</td>
> </tr></tbody></table></samp>

Acts similar to [<samp>.enum()</samp>](#function-enum) except that enum values are cloned before being given.

This can be used to make enums give a unique object with the same values as the stored reference every time it is
requested.

&nbsp;
## `FUNCTION` <samp>enum_next</samp>
```ruby
function(t: Table, k: Any): Any, Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The enum to get the next key of.</td>
> </tr></tbody></table></samp>

Acts similar to [<samp>next()</samp>][lua/next] except it works properly on enums.

You generally don't need to explicitly use this as enums automatically use this if given to
[<samp>pairs()</samp>][lua/pairs].

&nbsp;
## `FUNCTION` <samp>enum_iter</samp>
```ruby
function(t: Table, i: Integer): Integer?, Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>tbl</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The enum to get the next sequential key of.</td>
> </tr></tbody></table></samp>

Acts similar to the iterator returned by [<samp>ipairs()</samp>][lua/ipairs] except it works properly on enums.

You generally don't need to explicitly use this as enums automatically use this if given to
[<samp>ipairs()</samp>][lua/ipairs].
