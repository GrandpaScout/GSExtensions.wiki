# <samp>stringlib</samp>
> [!CAUTION]  
> Due to a limitation imposed by Figura, these cannot be used as string type methods like standard string library
> functions.

&nbsp;
## `FUNCTION` <samp>startswith</samp>
```ruby
pure function(str: String, substr: String): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> <th>substr</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The string to search in.</td>
> <td>The string to find.</td>
> </tr></tbody></table></samp>

Checks if a string starts with the given substring.

&nbsp;
## `FUNCTION` <samp>endswith</samp>
```ruby
pure function(str: String, substr: String): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> <th>substr</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The string to search in.</td>
> <td>The string to find.</td>
> </tr></tbody></table></samp>

Checks if a string ends with the given substring.

&nbsp;
## `FUNCTION` <samp>split</samp>
```ruby
pure function(str: String, pattern?: String, plain?: Boolean): Boolean
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> <th>pattern</th>
> <th>plain</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: ""</td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The string to split.</td>
> <td>The pattern to split on.</td>
> <td>The whether the pattern should be treated as a plain substring instead.</td>
> </tr></tbody></table></samp>

Splits a string at every instance of the given pattern. If the pattern is empty, the string is split at every character.

If `plain` is set, the pattern is treated as a plain substring instead.

&nbsp;
## `FUNCTION` <samp>patternsafe</samp>
```ruby
pure function(str: String): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The string to convert.</td>
> </tr></tbody></table></samp>

Converts a string into a version that is safe to use in Lua Patterns without triggering any special syntax.

&nbsp;
## `FUNCTION` <samp>filesize</samp>
```ruby
pure function(bytes: Integer, dec?: Boolean): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>bytes</th>
> <th>dec</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The amount of bytes to represent.</td>
> <td>Use decimal units instead of binary units.</td>
> </tr></tbody></table></samp>

Converts a number of bytes to a human-readable string.  
Supports suffixes up to quettabyte by default, but can be increased by modifying the local `fs_suffix` table.

Values are rounded up to 2 decimal places if needed.

&nbsp;
## `FUNCTION` <samp>trim</samp>
```ruby
pure function(str: String): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The string to trim.</td>
> </tr></tbody></table></samp>

Removes leading and trailing whitespace from a string.

&nbsp;
## `FUNCTION` <samp>trimleft</samp>
```ruby
pure function(str: String): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The string to trim.</td>
> </tr></tbody></table></samp>

Removes leading whitespace from a string.

&nbsp;
## `FUNCTION` <samp>trimright</samp>
```ruby
pure function(str: String): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>str</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td>Default: false</td>
> </tr><tr>
> <th>Description</th>
> <td>The string to trim.</td>
> </tr></tbody></table></samp>

Removes trailing whitespace from a string.
