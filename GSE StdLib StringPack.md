# <samp>stringlib</samp>
> [!CAUTION]  
> Due to a limitation imposed by Figura, these cannot be used as string type methods like standard string library
> functions.

&nbsp;
## `FUNCTION` <samp>pack</samp>
```ruby
pure function(fmt: String, ...: Any): String
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>fmt</th>
> <th>...</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The format of the packed string.</td>
> <td>The values to pack into a packed string.</td>
> </tr></tbody></table></samp>

Converts one or more values into a singular string by packing them according to the given format string.

The following format codes are supported:
<table><thead><tr>
<th>Code</th>
<th>Type</th>
<th>Description</th>
<th>Example</th>
</tr></thead><tbody><tr>
<th><samp>&lt;</samp></th>
<td>Meta</td>
<td>Sets that further values should be written in little-endian.</td>
<td>

```lua
string.pack(">H<H", 0x1234, 0x5678)    
"\x12\x34\x78\x56"
```
</td>
</tr><tr>
<th><samp>&gt;</samp></th>
<td>Meta</td>
<td>Sets that further values should be written in big-endian.</td>
<td>

```lua
string.pack("H>H", 0x1234, 0x5678)    
"\x34\x12\x56\x78"
```
</td>
</tr><tr>
<th><samp>=</samp></th>
<td>Meta</td>
<td>Sets that further values should be written in little-endian.
<br>Alias of <samp><b>&lt;</b></samp>.</td>
<td>

```lua
string.pack(">H=H", 0x1234, 0x5678)    
"\x12\x34\x78\x56"
```
</td>
</tr><tr>
<th><samp>b</samp></th>
<td>Integer</td>
<td>Writes a signed byte.</td>
<td>

```lua
string.pack("bb", -62, 127)    
"\xC2\x7F"
```
</td>
</tr><tr>
<th><samp>B</samp></th>
<td>Integer</td>
<td>Writes an unsigned byte.</td>
<td>

```lua
string.pack("BB", 192, 127)    
"\xF3\x0C"
```
</td>
</tr><tr>
<th><samp>h</samp></th>
<td>Integer</td>
<td>Writes a signed short.</td>
<td>

```lua
string.pack("hh", 1560, -25433)    
"\x18\x06\xA7\x9C"
```
</td>
</tr><tr>
<th><samp>H</samp></th>
<td>Integer</td>
<td>Writes an unsigned short.</td>
<td>

```lua
string.pack("HH", 5327, 38432)    
"\xCF\x14\x20\x96"
```
</td>
</tr><tr>
<th><samp>i<i>n</i></samp></th>
<td>Integer</td>
<td>Writes a signed integer <i>n</i> bytes long.
<br>If <i>n</i> is omitted, it defaults to 4.
<br><i>n</i> may be an integer 1-4.</td>
<td>

```lua
string.pack("i3xi", 2362724, -215126223)    
"\x64\x0D\x24\x00\x31\x6F\x2D\xF3"
```
</td>
</tr><tr>
<th><samp>I<i>n</i></samp></th>
<td>Integer</td>
<td>Writes an unsigned integer <i>n</i> bytes long.
<br>If <i>n</i> is omitted, it defaults to 4.
<br><i>n</i> may be an integer 1-4.</td>
<td>

```lua
string.pack("I3xI4", 7347854, 346742753)    
"\x8E\x1E\x70\x00\xE1\xDF\xAA\x14"
```
</td>
</tr><tr>
<th><samp>f</samp></th>
<td>Number</td>
<td>Writes a single-precision floating point number.</td>
<td>

```lua
string.pack("ff", math.pi, 0 / 0)
"\xDB\x0F\x49\x40\x00\x00\xC0\x7F"    
```
</td>
</tr><tr>
<th><samp>d</samp></th>
<td>Number</td>
<td>Writes a double-precision floating point number.</td>
<td>

```lua
string.pack("d", math.pi)
"\x18\x2D\x44\x54\xFB\x21\x09\x40"    
```
</td>
</tr><tr>
<th><samp>n</samp></th>
<td>Number</td>
<td>Writes a double-precision floating point number.
<br>Alias of <samp><b>d</b></samp>.</td>
<td>

```lua
string.pack("n", math.exp(1))
"\x69\x57\x14\x8B\x0A\xBF\x05\x40"    
```
</td>
</tr><tr>
<th><samp>c<i>n</i></samp></th>
<td>Number</td>
<td>Writes a string <i>n</i> bytes long.</td>
<td>

```lua
string.pack("c11", "Hello world")    
"Hello world"
```
</td>
</tr><tr>
<th><samp>z</samp></th>
<td>Number</td>
<td>Writes a string terminated with a null byte <code>\x00</code>.</td>
<td>

```lua
string.pack("z", "foobar")    
"foobar\x00"
```
</td>
</tr><tr>
<th><samp>s<i>n</i></samp></th>
<td>Number</td>
<td>Writes the length of the string as an unsigned integer <i>n</i> bytes long and then writes the string.
<br>If <i>n</i> is omitted, it defaults to 4.
<br><i>n</i> may be an integer 1-4.</td>
<td>

```lua
string.pack("s2", "授人以魚不如授之以漁")    
"\x1E\x00授人以魚不如授之以漁"
```
</td>
</tr><tr>
<th><samp>x</samp></th>
<td>Padding</td>
<td>Writes a padding null byte <code>\x00</code>.</td>
<td>

```lua
string.pack("bxxB", -1, 255)    
"\xFF\x00\x00\xFF"
```
</td>
</tr><tr>
<th><samp>␣</samp></th>
<th>&mdash;</th>
<td>Spaces are ignored and can be used for padding the format string.</td>
<td>

```lua
string.pack("b HH", 127, 53236, 17425)    
"\x7F\xF4\xCF\x11\x44"
```
</td>
</tr></tbody></table>

The following codes are unsupported:
<table><thead><tr>
<th>Code</th>
<th>Type</th>
<th>Reason</th>
</tr></thead><tbody><tr>
<th><samp>!<i>n</i></samp></th>
<td>Meta</td>
<td>Not implemented.</td>
</tr><tr>
<th><samp>l</samp></th>
<td>Integer</td>
<td>64-bit integers are not supported by Lua 5.2.</td>
</tr><tr>
<th><samp>L</samp></th>
<td>Integer</td>
<td>64-bit integers are not supported by Lua 5.2.</td>
</tr><tr>
<th><samp>j</samp></th>
<td>Integer</td>
<td>Lua integers do not exist in Lua 5.2.</td>
</tr><tr>
<th><samp>J</samp></th>
<td>Integer</td>
<td>Lua integers do not exist in Lua 5.2.</td>
</tr><tr>
<th><samp>T</samp></th>
<td>Integer</td>
<td><code>size_t</code> cannot be defined in Lua.</td>
</tr><tr>
<th><samp>X<i>op</i></samp></th>
<td>Padding</td>
<td>Not implemented.</td>
</tr></tbody></table>

&nbsp;
## `FUNCTION` <samp>unpack</samp>
```ruby
pure function(fmt: String, str: String): ...Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>fmt</th>
> <th>str</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The format of the packed string.</td>
> <td>The string to unpack.</td>
> </tr></tbody></table></samp>

Unpacks a string created with [<samp>string.pack()</samp>](#function-pack).

This function uses the same format code table defined in [<samp>string.pack()</samp>](#function-pack).

&nbsp;
## `FUNCTION` <samp>packsize</samp>
```ruby
pure function(fmt: String): ...Any
```
> <samp><table><thead><tr>
> <th>ARGUMENTS</th>
> <th>fmt</th>
> </tr></thead><tbody><tr>
> <th>Properties</th>
> <td></td>
> </tr><tr>
> <th>Description</th>
> <td>The format of the packed string.</td>
> </tr></tbody></table></samp>

Gets the length a packed string using the given pack format would have.  
If format codes `s` or `z` are used, this function will throw as these codes have a varaible size which cannot be
defined without a value to use.

This function uses the same format code table defined in [<samp>string.pack()</samp>](#function-pack).
